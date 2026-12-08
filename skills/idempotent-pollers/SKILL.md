---
name: idempotent-pollers
description: Write scheduled pollers and sync jobs (every few minutes against a CRM, calendar, inbox or API) that cannot loop, duplicate or die silently. Use when building or debugging a job that "checks every N minutes and updates records".
---

# Pollers that behave

Real failure: a tagger running every 5 minutes re-tagged the same contacts thousands of times over four days because
"already tagged" was never recorded. Another created duplicate CRM records from the same booking.

## Rules

1. **Write only if different.** Read the current value; skip if it already equals the target. This alone stops loops.
2. **Cursor or processed-set.** Persist the last seen timestamp/id, or a set of processed keys, in durable storage.
   Advance it only after the side effect succeeded.
3. **Natural keys for creates.** Look up by an external id (booking uid, email, event id) before creating; store the
   mapping. Prefer upsert APIs.
4. **Per-run cap and circuit breaker.** If one run wants to change more than N records, stop and alert: something upstream changed.
5. **Heartbeat.** Log one line per run (`ok, 0 to do`), so "quiet" and "dead" look different. Alert when the heartbeat stops.
6. **Supervision.** Run under the process supervisor (systemd, pm2, the platform's scheduler) with restart on failure;
   a process started by hand will not come back after a crash.
7. **Backoff on errors**, and record the error with the run so the audit can see "last success" and "last error" separately.
8. **One owner per side effect.** If an iPaaS scenario and a server job both react to the same event, turn one off and
   record which.
