# Design: two-way sync of customer and contact records

## 1. Assumptions and open questions

### 1.1 Edit rate

- Peak: 20 edits per second, with Salesforce and portal edits counted together.
- Quiet hour: about 0.1 edits per second, roughly 360 an hour (overnight and weekends).
- Why: with 5 million records, I assume about 1% are edited on a normal day. That is 50,000 edits a day, or about 0.6 a second averaged over the day. Edits cluster in working hours, so peak is roughly 30 times the daily average, which gives 20 a second. A quiet hour sits well below the daily average, because the average is pulled up by the working-hours clusters.
- Safe side for the numbers: I treat all 20 a second as outbound to Salesforce. In reality only the portal's share goes out, so this overstates the load.
- One call per edit: I count one Salesforce API call per edit, which is the worst case. If several edits to one record are waiting in the queue, they can be merged into one call. That would shrink the backlog, but I do not rely on it in the numbers.
- Steady-state rate: I run at 50 calls a second, half of the 100 cap, to leave room for retries.
- Catch-up rate: during the drain I raise the rate to 80 a second and keep 20 a second of the cap free for retries.
- Outage arithmetic (6 hours):
  - 6 hours is 21,600 seconds. At 20 edits a second, the backlog is 21,600 × 20 = 432,000 queued calls.
  - New edits keep arriving while we drain. At 80 a second, 80 − 20 = 60 a second is free for the backlog.
  - 432,000 ÷ 60 = 7,200 seconds, which is 120 minutes to catch up.
  - At the steady-state rate of 50 a second, it would be 432,000 ÷ (50 − 20) = 14,400 seconds, which is 240 minutes. That is why I raise the rate for the drain.
  - The reconciliation queries (section 1.4, question 1) also count toward the cap. I assume they are a small number of bulk requests, so they do not change the result materially.

### 1.2 Changed fields only, or the full record

- I assume changed fields only. The sample webhook looks like that, and it makes merging easy: each field is judged on its own.
- If a full record arrives, I do not compare it to our current stored value. Our current value may be a portal edit that Salesforce has not seen yet. I compare it to the last Salesforce value we have recorded for that field (`sf_last_value`, see section 4). Only fields that differ from that baseline are treated as changed by this event, and they go through the same per-field rule as a normal webhook.
- Why this baseline: take the case where a finance user sets the city to Noida, and Salesforce still says Delhi. A sales user then changes the phone, and the full-record webhook carries city = Delhi. Against our current value (Noida), Delhi would look like a change and would overwrite the finance edit. Against `sf_last_value` (Delhi), it is not a change, so it is dropped. The city stays Noida.

### 1.3 What decides which edit wins (summary; details in section 7)

- Each field has its own edit time, stored per field.
- Webhook: `occurredAt`. The tiebreak for equal times is `eventId`, compared as a string.
- Portal save: the Postgres transaction commit time (`now()` on the database), not a portal server clock and not the browser clock. One database clock means several portal servers cannot disagree. The actor is the logged-in user, not something the client sends.
- Both sides are compared only inside the skew window rule in section 7.

### 1.4 Open questions, and what changes if the answer goes the other way

1. **Can we ask Salesforce for records changed in a time window?** I assume yes (for example, a query on last-modified time). It is not in the brief, so it is an assumption. If the answer is no, changes made in Salesforce during the 6 hours that did not reach us are lost, and the only protection is Salesforce retrying webhooks. I would then need to ask the client for a replay feature.
2. **Does the Salesforce API support a conditional update** (update only if the field still has the value we last saw)? I assume no, because the brief does not give it. If yes, the outbound path becomes safe against concurrent edits without any timestamp comparison.
3. **What is the skew between the Salesforce clock and our database clock?** I assume under 5 seconds. If it is larger, the skew window in section 7 has to be widened, and more conflicts fall to the tiebreak.
4. **When two portal users edit the same field, what does the second one see?** I assume the later commit wins, the earlier value stays in history, and the second user's screen refreshes on the next load. If the client wants a warning ("someone else changed this"), I would add a version check on save.
5. **Webhook shape.** Assumed changed fields only (see 1.2). If Salesforce always sends the full record, the diff against `sf_last_value` becomes the normal path, not the exception.
6. **Does one API call carry several fields of a record?** Assumed yes, but the numbers count one call per edit anyway.
7. **Peak rate.** If the real peak is 5 times higher (100 edits a second, all outbound), it reaches the whole 100 a second cap. Steady state at 50 a second would fall behind, and there would be no headroom for retries or catch-up, so the backlog would never drain. I would then need to merge several edits to one record into one call, or ask the client for a higher cap.

## 2. The systems, who calls whom

Decision: two processes from one codebase, with Postgres as the handoff between them.

```
Sales user -> Salesforce --(A) HTTPS webhook--> [Webhook/API service] --writes--> Postgres
Finance user -> Portal ----(portal save)------> [Webhook/API service] --writes--> Postgres
                                                                                    |  outbound_jobs table
Salesforce <--(B) HTTPS record API-- [Sync worker] <------------------reads---------+
```

### The two processes

- **Webhook/API service.**
  - It receives Salesforce webhooks and portal saves.
  - It checks the request, applies it to Postgres in one transaction, and replies.
  - It never calls Salesforce.
- **Sync worker.**
  - It reads pending jobs from Postgres and calls the Salesforce record API.
  - It is the only place that sends to Salesforce, so the 100/s cap is enforced in one place (we run at 50/s steady, 80/s catch-up).
  - It receives no inbound calls.
  - Rate cap and ordering: I run one active sender. The cap is shared by everything that calls Salesforce, so two workers with separate counters could together go over 100/s. A second worker may run only if it shares one limiter (for example a token counter row in Postgres). 50 to 80 calls a second is small, so one sender is enough.

### What crosses between them

Rows in the `outbound_jobs` table in Postgres. A job is "record X, these changed fields, create or update". The service writes it and the worker reads it.

### Why Postgres and not the alternatives

- In-memory queue: lost on restart, which the brief explicitly forbids.
- Broker (SQS or Redis): another system to run. It also creates a two-write problem: the edit could be saved but the message lost, or the reverse. With Postgres, the edit and its job are saved in one transaction, so either both exist or neither does.
- Postgres: 50 jobs a second is tiny for it. The worker claims jobs with `FOR UPDATE SKIP LOCKED`. It claims only the oldest pending job of each record, so two jobs for one record are never sent out of order or at the same time.

### Why two processes and not one

- If the worker is slow or stuck on a Salesforce outage, webhooks and portal saves keep working.
- I can restart or scale each side on its own, within the one-sender rule above.

### Interfaces

- Salesforce to us: `POST /webhooks/salesforce` over HTTPS. I assume a shared-secret signature check.
- Portal to us: `PATCH /records/:id`. The actor comes from the logged-in session. The save gets a client-supplied idempotency key, so a double-click does not make two edits.
- Us to Salesforce: record API create (`POST`) and update (`PATCH`).

### Identity of a record

- A record created in the portal gets our own id first. I assume Salesforce has an External ID field we can fill with it, so a retried create does not make a second record. If not, the create needs a lookup first.
- Inbound lookup order: by `sf_id`, then by External ID, then create a new record. The last step is for a record created in Salesforce. The second step is for the echo of our own create, which arrives with a Salesforce id we have not stored yet.
- When our create succeeds, we store the returned Salesforce id in `records.sf_id`.

## 3. Subproblems, in the order I would build them

Risk here means the cost of being wrong: a mistake in an early item forces a redo of everything built on it. The riskiest items come first, and each is named as a problem before any component is added for it.

0. **Close the unknowns that change the design (no code).**
   - Questions 1, 2 and 3 in section 1.4 (changed-records query, conditional update, clock skew) decide the conflict rule and the outage recovery.
   - Why first: asking the client is cheap now and expensive after the design is built on a wrong guess.
1. **Per-field data model and history.**
   - Each field stores its current value, `sf_last_value`, the time and source of the edit that set it (`last_sf_at`, `last_portal_at`), and the actor.
   - Every change goes into an append-only history table.
   - Why: every other rule (order, duplicates, loops, conflicts) depends on this shape. If it is wrong, everything on top is redone.
2. **The winner rule (conflict and out-of-order).**
   - Same side: each clock is compared only with itself, per field.
   - Opposite sides: the skew-window rule in section 7.
   - An older edit is kept in the history but does not become the current value.
   - Why: it is the hardest logic and the most likely to be subtly wrong. It is pure logic, so it can be tested with no network.
3. **Inbound path (webhook to Postgres).**
   - Authenticate the webhook (shared secret or signature), store it, and answer 2xx quickly so Salesforce does not time out and resend.
   - Drop a repeated `eventId` with a unique constraint, apply the winner rule, and save, all in one transaction.
   - Rule: an inbound change never creates an outbound job. This is the structural half of the loop rule.
   - Why: small once 1 and 2 exist. It also covers the duplicate and out-of-order rules.
4. **Loop prevention.**
   - Structural rule above: only a portal-origin edit creates an outbound job.
   - Echo check: when our own update comes back as a webhook, treat it as a no-op if its value equals what we sent (`sf_last_value` or the pending job's value). The integration user in `changedBy` is only a cheap first filter, because it can be wrong if someone else uses that account.
   - Why before outbound: otherwise a loop starts the first time outbound is tested.
5. **Outbound queue in Postgres.**
   - A portal edit is saved together with a pending job, in one transaction, so there is never an edit without a job.
   - Jobs survive a restart.
   - Jobs for the same record are sent in order, and several waiting jobs for one record may be merged into one call.
   - Why before the worker: the outage rule depends on the work being on disk.
6. **Sync worker with the rate limit.**
   - Steady state 50 calls a second, catch-up 80 a second, both counting retries. Slow down when Salesforce says to, and keep the job.
   - Retry failures without losing the job.
   - 30-second target: the worker polls for new jobs every second or two, so the sync delay stays well under 30 seconds when both systems are up.
   - Why: it holds the outage and catch-up risk. It needs the queue (5) first.
7. **Outage recovery.**
   - After the outage: reconcile with the changed-records query (question 1), apply the results through the winner rule, then drain the queue, dropping any push a newer Salesforce edit now beats (section 7).
   - Why: it depends on an assumed API, so it is the riskiest part of the outage plan. It comes after 6 because it uses the worker.
8. **Fake Salesforce and demo (optional code).**
   - Check the four rules end to end: a duplicate, an older event after a newer one, an echo that must not be sent back, and a restart while Salesforce is down.
   - Why last: it checks the earlier work rather than adding to it.

The thread running through this: the risky parts are the data rules (1 and 2) and the durability and rate behaviour (5 to 7). Everything else is plumbing around them. The data rules come first because they are cheap to test and costly to get wrong. I add a component, such as the queue or the worker, only when a specific subproblem needs it.
## 4. The data we store

### `records`, one row per customer or contact

- `id` (uuid, primary key), `sf_id` (unique, null until Salesforce knows it), `external_id` (our id, sent to Salesforce), `object_type` ('Customer' or 'Contact'), `created_at`.
- A contact's customer is a field (`customer`) in `record_fields`, not a column here. That way a change of customer gets history and the winner rule like any other field.

### `record_fields`, the current value of each field

- Primary key is `(record_id, field_name)`.
- Columns:
  - `value`: the current value.
  - `set_by`: 'sf' or 'portal', whichever won.
  - `sf_last_value`: the last value Salesforce is known to hold for this field. It is the baseline for a full-record webhook (section 1.2) and for echo detection.
  - `last_sf_at`: the highest Salesforce `occurredAt` applied to this field, and `last_sf_event_id`, its tiebreak.
  - `last_portal_at`: the Postgres commit time of the latest portal edit, and `portal_version`, its tiebreak.
  - `updated_at`, `updated_by`: for audit only. They are not used in any comparison.
- Fields are rows rather than columns, so edits to different fields never touch the same row. That keeps merging simple.
- A webhook that loses to a newer portal edit still updates `sf_last_value` and `last_sf_at`, because they describe what Salesforce holds, not what we show. Only `value` stays unchanged.
- The winner for a field comes from `last_sf_at` and `last_portal_at` under the rule in section 7.

### `field_history`, append-only, never updated or deleted

- `id`, `record_id`, `field_name`, `old_value`, `new_value`, `source`, `actor`, `event_time` (the source's own clock), `recorded_at` (our clock), `event_id` (null for portal edits), `became_current` (false if it lost), `reason` (why it lost).
- A losing edit is still written here, which meets the "dropping history is losing a change" rule.

### `processed_events`, for duplicates

- `event_id` (primary key), `received_at`. We insert it in the same transaction as the apply. If the insert hits a conflict, the webhook is a duplicate, and we return 200 and do nothing.
- Rows can be pruned after a retention period (for example 30 days). Left out this weekend.

### `outbound_jobs`, the handoff to the worker

- `id`, `record_id`, `op` ('create' or 'update'), `changed_fields` (the field names), `sent_values` (json of the values actually sent, filled in when the call succeeds, used to recognise the echo), `edit_at` (the portal commit time of the edit), `status` (pending, in_flight, done, failed), `attempts`, `next_attempt_at`, `locked_until`, `last_error`, `created_at`, `sent_at`.
- Only portal edits create jobs.
- Before sending, the worker checks each field against `record_fields`. If a newer Salesforce edit now holds it, the field is dropped from the job (section 7).
- Done jobs are kept for a while (for example 24 hours) so we can recognise an echo.

### How these support the rules

- **Duplicate:** the `processed_events` primary key.
- **Out of order:** `last_sf_at` per field, plus `became_current` in the history.
- **Loop:** inbound handling never writes to `outbound_jobs`. An echo is recognised by two things together: the integration user in `changedBy`, and a done job that sent the same value for that field. The echo changes only `sf_last_value`. It never touches `value`.
- **Outage:** pending jobs are rows, so they survive a restart.

### Why the echo needs the done job, not just "value equals current"

Finance sets the city to A, and we send it. Two seconds later, before the echo of A arrives, finance sets it to B. The echo of A now arrives with a Salesforce time inside the 5-second skew window of B. By section 7, Salesforce wins inside the window, so A would replace B. Matching the echo to the done job that sent A prevents that.

### Open points

- **Integration user (assumption to confirm).** The echo rule needs Salesforce to tell us who made a change, so we need a dedicated integration user in `changedBy`. If it cannot, echoes fall back to the value match alone, and the case above becomes possible.
- **Parent not yet known.** A contact webhook can arrive before its customer. I would store the customer's Salesforce id and resolve it when the customer arrives.
- **History growth.** At 5M records and a few fields each, `field_history` will be large. Partitioning it by date is left out of this weekend's work.

## 5. The inbound path (Salesforce to Postgres)

1. Salesforce sends `POST /webhooks/salesforce`. The service checks the signature and the shape of the body. A bad signature gets 401 and nothing is stored. Fields outside the allowed list are ignored and logged.
2. Open a Postgres transaction.
3. Insert `eventId` into `processed_events` with `ON CONFLICT DO NOTHING`. If no row was inserted, this is a duplicate. Commit, return 200, and stop (section 8).
4. Find the `records` row by `sf_id`, then by `external_id`. If none exists, create it, with its `record_fields` rows, from the webhook. This covers creates that start in Salesforce. (The lookup by `external_id` is what matches the echo of a record we created ourselves.)
5. Lock that `records` row with `SELECT ... FOR UPDATE`. This makes a webhook and a portal save on the same record take turns.
6. For each field in `changedFields`, read its `record_fields` row and decide, in this order:
   1. **Echo of our own write.** `changedBy` is the integration user, and a done job in `outbound_jobs` sent this same value for this field. Set `sf_last_value` only. Leave `value` and the times alone, and write no history (the portal edit is already in history). Stop for this field (section 9).
   2. **Older than Salesforce's own latest.** `occurredAt` is strictly older than `last_sf_at`. Insert a `field_history` row with `became_current = false`, and change nothing else. (If the times are equal, the higher `eventId` wins, so the result does not depend on arrival order.)
   3. **Newer for Salesforce, so it is Salesforce's latest value.** Set `sf_last_value` and `last_sf_at = occurredAt` (and `last_sf_event_id`). Then decide whether it also becomes the current value:
      - If the current value was set by Salesforce, it becomes current.
      - If the current value was set by the portal, apply the cross-side rule in section 7. It becomes current unless `occurredAt` is earlier than `last_portal_at` by more than the skew window. Inside the window, Salesforce wins the tiebreak. If it loses, it is history only, with `became_current = false` and the reason.
   4. **If it becomes current:** update `value`, `set_by = 'sf'`, `updated_at = now()` and `updated_by = changedBy`, and insert a `field_history` row with `became_current = true`. If a pending job holds this field, remove the field from the job (section 7).
   5. If the value already equals the current value, change no `value` and write no extra history. The times in step 3 still move forward.
7. Write nothing to `outbound_jobs`. Inbound changes never go back out.
8. Commit and return 200.

If a full record arrives: in step 6, compare each field to `sf_last_value` (section 1.2), not to `value`. Fields equal to `sf_last_value` are skipped. Only the real differences go through the steps above.

## 6. The outbound path (portal to Salesforce)

**Portal save, handled by the service**

1. A finance user saves, so the portal sends `PATCH /records/:id` with an idempotency key. A repeated key returns the earlier result. The actor is the logged-in user.
2. Check that every field is one of the allowed fields.
3. Open a transaction and lock the `records` row.
4. Take the edit time after the lock is held, with `clock_timestamp()` on the database. `now()` would give the transaction start, which can be earlier than a save that locked the row first. Never use the browser or the portal server clock.
5. For each field, skip it if the value is unchanged. Otherwise:
   - If the field's current value was set by Salesforce, apply the section 7 rule. The portal edit wins only if the edit time is later than `last_sf_at` by more than the skew window. Otherwise Salesforce wins, and the portal edit is history only with `became_current = false`, no job is written for it, and the response tells the user the field was changed in Salesforce at the same time.
   - Otherwise update `record_fields`: `set_by = 'portal'`, `last_portal_at` = the edit time, `portal_version` + 1, `updated_at`, `updated_by = actor`. `last_sf_at` and `sf_last_value` are not touched. Insert a `field_history` row with `source = 'portal'` and `became_current = true`.
6. If anything became current, write an `outbound_jobs` row with `status = 'pending'`, the changed field names and `edit_at`. If the record already has a pending job (not in flight), add the field names to it instead of creating a second job.
7. Commit and answer the user. They never wait on Salesforce.

**Sync worker, running continuously**

8. Claim ready jobs: `status = 'pending' AND next_attempt_at <= now()`, ordered by `created_at`, using `FOR UPDATE SKIP LOCKED`. Skip a record that already has an `in_flight` job, so jobs for one record are never sent in parallel or out of order. Set `status = 'in_flight'` and `locked_until = now() + 60s`. A crashed worker's jobs are picked up again once `locked_until` passes.
9. Build the request body from the current `record_fields` values for the job's field names, not values saved at enqueue time. Drop any field whose `set_by` is now `'sf'`, because a newer Salesforce edit holds it (section 7). If no field is left, mark the job `done` without calling Salesforce.
10. If the job is a contact and its customer has no `sf_id` yet, put the job back with a later `next_attempt_at`. Otherwise take a token from the rate limiter (50 a second, 80 in catch-up), and call the Salesforce create (using our id as the External ID) or update.
11. Handle the result:
    - 2xx: `status = 'done'`, `sent_at = now()`, and save the values sent in `sent_values` (used to recognise the echo). For a create, save the returned `sf_id` on `records`.
    - 429, 503, a timeout, or unreachable: `status = 'pending'`, `attempts` + 1, and `next_attempt_at` from `Retry-After` if given, otherwise exponential backoff with jitter. Also pause the rate limiter for that time. The job is kept.
    - 401 or 403: treat like unreachable. Pause the worker and alert. An expired credential must not turn every job into a permanent failure.
    - Other 4xx (for example a validation error): `status = 'failed'`, with `last_error` saved, and an alert. The row stays. It does not block the record: the next edit creates a new job, which sends the current values.
12. Every attempt takes a token, so retries count against the cap.

**The 30-second budget (both systems up)**

| Step | Portal to Salesforce | Salesforce to portal |
|---|---|---|
| Commit or receive | commit ≤ 0.1 s | webhook delivery by Salesforce, assumed ≤ 5 s (not ours) |
| Wait for pickup | worker poll ≤ 1 s | none, applied in the request |
| Rate-limit wait | about 0 (20/s load against a 50/s limit) | none |
| Our work | API call ≈ 2 s typical | transaction ≤ 0.5 s |
| **Typical total** | **about 3 s** | **about 6 s** |
| One retry allowed | 0.1 + 1 + 10 (timeout) + 2 (backoff) + 2 = about 15 s | not applicable |

Both are under 30 s. One failed attempt still fits. A second failed attempt does not, and the thirty seconds only applies while both systems are up.

## 7. The rule when both sides change the same record

The rule does not use "whichever our system processes last wins". Processing order is arrival order, and arrival order is accidental. Two cases show why:

- After the outage, an old portal edit from hour 1 drains and lands after a newer Salesforce edit. By arrival order, the old edit would win.
- A delayed webhook for an old Salesforce edit arrives after a newer portal edit. By arrival order, the old edit would win.

The rule instead uses event time, not arrival time.

- Different fields of one record: both survive. Each field is judged on its own.
- Same field, same side: later edit time wins. Webhooks compare `occurredAt` with the stored Salesforce time for that field. Portal saves compare the database commit time with the stored portal time for that field. Equal times are broken by `eventId` for webhooks, and by a per-record version number for portal saves.
- Same field, opposite sides: compare the Salesforce `occurredAt` with the portal commit time. If they differ by more than the skew window (5 seconds, see question 3), the later one wins. If they are inside the window, Salesforce wins, because the sales side is the system the client's CRM team treats as the record of truth. This is a tiebreak chosen for being deterministic, not a claim that it is more correct. Both edits stay in the history either way.
- Dropped edits are never deleted. They are written to the history with the reason ("older than current", "inside skew window, lost tiebreak").

### Outbound, after an outage

Before the queue drains after an outage, run the reconciliation from question 1 first, so any Salesforce changes that never arrived as webhooks are applied through the rules above. Then, for each queued portal edit, check the field's current winner in our database. If a newer Salesforce edit now holds the field, drop the push for that field and keep the portal edit in history. Only edits that still hold the field are sent. This keeps an hour-1 portal edit from overwriting a newer Salesforce edit.

If the reconciliation query is not available (question 1 answered no), this check can only use the webhooks we did receive, and a residual risk remains. I would flag it to the client.

## 8. Duplicate and out-of-order webhooks

- **Duplicate.** `processed_events.event_id` is a primary key and is inserted in the same transaction as the apply. A second delivery fails the insert, so we return 200 and do nothing. If we crash before commit, the event is not marked, so Salesforce's retry is processed normally.
- **Older after newer.** Each field keeps `last_sf_at`. A webhook for a field with an earlier `occurredAt` is written to `field_history` with `became_current = false`, and the current value stays. If the times are equal, the higher `eventId` wins.
- **Example.** Phone 111 at 10:00:05 arrives after phone 222 at 10:00:09. 222 stays current, and 111 is kept in history only. A city change in the same webhook is judged on its own `last_sf_at`, so it is unaffected.
- **Older Salesforce event after a newer portal edit** is the cross-side case, handled in section 7.
- **Not covered here:** a webhook that never arrives at all. Section 10 handles that.

## 9. Stopping the loop

Two layers:

1. **Inbound never creates jobs.** Only portal saves write to `outbound_jobs`. This stops a loop at its source, whatever the echo looks like.
2. **The echo changes nothing.** After we send city = Noida, Salesforce will probably send a webhook for city = Noida. We recognise it by two things together: `changedBy` is the dedicated integration user, and a done job sent this same value for this field. It only updates `sf_last_value`.

Why layer 2 does not just compare "value equals current": finance sets city A and we send it. Two seconds later, finance sets city B, before the echo of A arrives. A comparison with the current value (B) sees a difference, and by section 7 a Salesforce event within the 5-second window wins, so A would replace B. Matching the echo to the done job that sent A avoids this.

Late echo of an older value: if someone set city = Delhi in Salesforce after our write, our echo has an earlier `occurredAt` than `last_sf_at`, so it is history only (section 8).

Assumption to confirm: a dedicated integration user is visible in `changedBy`. If not, echoes fall back to matching the done job's value alone, and the A-then-B case above can happen.

## 10. The 6-hour outage

Assumed load: 20 edits per second at peak, all counted as outbound. This is the worst case.

**What is on disk during the outage**
- Portal saves keep working.
- Every save adds or merges a row in `outbound_jobs`, which is on disk, so a restart loses nothing. Jobs that were `in_flight` when the process died are picked up again after `locked_until`.
- The worker gets errors, backs off, and probes occasionally. It keeps every job.

**Backlog**
- 6 hours = 6 × 3,600 = 21,600 seconds.
- 21,600 × 20 = 432,000 jobs at most. Merging pending jobs for the same record makes the real number lower, but the numbers do not rely on it.

**Drain time** (new edits keep arriving at 20 a second, so free capacity is the speed minus 20)

| Worker speed | Free capacity | Time to drain |
|---|---|---|
| Normal, 50/s | 30/s | 432,000 ÷ 30 = 14,400 s = 240 min |
| **Catch-up mode, 80/s (used)** | 60/s | 432,000 ÷ 60 = 7,200 s = **120 min** |
| Theoretical limit, 100/s | 80/s | 432,000 ÷ 80 = 5,400 s = 90 min |

Catch-up mode runs at 80/s, which leaves 20 calls a second of the cap for retries and the reconciliation calls below. It switches back to 50/s once the backlog is empty. The theoretical row is for comparison only, because it leaves no room for retries.

**Recovery order**
1. Salesforce is reachable again. The worker's probe succeeds.
2. Reconcile first. Ask Salesforce for records changed since the outage began, and apply each result through the normal inbound path (section 5), so the same duplicate and ordering rules apply.
3. Then drain the queue in catch-up mode. Before each send, the worker drops any field that a newer Salesforce edit now holds (section 6, step 9, and section 7).

**Webhooks lost during the outage**
- Salesforce may never resend them.
- Assumption: we can ask Salesforce for records changed since the outage started, for example by `SystemModstamp` (question 1 in section 1.4).
- At an assumed 200 records per page, and counting the same 432,000 as changes, that is 432,000 ÷ 200 = 2,160 calls. At 80 a second that takes 2,160 ÷ 80 = 27 seconds of cap, which is small next to the outbound drain.
- If this query does not exist, those Salesforce edits are lost unless we already have them. That is an open question for the client.

## 11. Three numbers to watch, and when to call someone

| Number | Normal | Warn | Call someone | Why this value |
|---|---|---|---|---|
| Age of the oldest ready job (pending and past its `next_attempt_at`) | under 5 s | 30 s | 60 s | 30 s is the sync target. At 60 s we have missed it twice over. |
| Number of pending jobs | under 100 | 1,000 | 1,500 and rising | At 50 a second, 1,500 jobs is 30 s of work. Beyond that the worker cannot clear the queue within the target even at full speed. |
| Jobs in `failed`, and 429 responses | none | any failed job (a ticket) | any 429, or failed jobs rising | A 429 means we went over the cap. A failed job is an edit that Salesforce rejected and that nobody has fixed. |

During a known Salesforce outage the first two are expected to grow, so the alert is a notification and not a page. It becomes a page if Salesforce is reachable and they are still rising.

## 12. What is left out of this weekend's work

- Deletes, a visual user interface, a second region, and a load test against real Salesforce (out of scope in the brief).
- Partitioning `field_history` by date, and pruning `processed_events` and done jobs after their retention period.
- More than one sender. It needs a shared limiter, which is described but not designed in section 2.
- Drift checks outside an outage, such as a periodic reconcile over a recent window. A single lost webhook leaves the two sides different until the next edit or the next outage recovery. I would add this next.
- A tool to inspect and replay `failed` jobs. For now they are fixed by hand.
- A conditional update on the Salesforce side (question 2). If Salesforce supports it, it would replace the skew-window rule on the outbound path.
- Validation beyond the field list and basic phone and email checks.
