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

## 3. Subproblems, in the order I would build them

Risk here means the cost of being wrong: a mistake in an early item forces a redo of everything built on it. The riskiest items come first, and each is named as a problem before any component is added for it.

0. **Close the unknowns that change the design (no code).**
   - Questions 1, 2 and 3 in section 1.4 (changed-records query, conditional update, clock skew) decide the conflict rule and the outage recovery.
   - Why first: asking the client is cheap now and expensive after the design is built on a wrong guess.
1. **Per-field data model and history.**
   - Each field stores its current value, `sf_last_value`, the time and source of the edit that set it (`sf_time`, `portal_time`), and the actor.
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

## 7. The rule when both sides change the same record

This section replaces my earlier "whichever our system processes last wins" rule. Processing order is arrival order, and arrival order is accidental. Two cases showed it was wrong:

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

## Still to write

Section 2 (systems, who calls whom, whether the webhook endpoint and sync worker are one service or two, and what crosses between them), section 4 (the data: per field `value`, `sf_last_value`, `sf_time`, `portal_time`, plus the append-only history table, a processed-events table and the outbound job table), sections 5 and 6 (inbound and outbound paths), 8 (duplicates and out-of-order), 9 (the loop rule), 10 (the outage, with the arithmetic from 1.1), 11 (three numbers to watch and when to call someone), and 12 (what is left out).







