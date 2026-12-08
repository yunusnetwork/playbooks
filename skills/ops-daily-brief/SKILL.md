---
name: ops-daily-brief
description: Build a morning operations brief for a small company from live systems (calendar, task/CRM tool, bank, pipeline) and push it to a chat app. Use when asked for a daily brief, status digest or "what needs my attention today".
---

# Daily operations brief

## Content, in this order

1. **Needs attention**: anything that requires a decision today, with the evidence (balance below threshold, a failed
   automation, an overdue client task, a meeting without prep).
2. **Today's calls**: time in the reader's zone, who, which company, link to the record, prep status.
3. **Tasks**: due today / overdue, grouped by client.
4. **Cash**: balances per account and the change since yesterday; runway only if burn is known. Read live; never estimate
   a balance.
5. **Automation health**: last success per scheduled job; anything silent longer than its schedule allows.

## Rules

- Every number comes from a live read in this run; say "unavailable" if a source fails instead of reusing yesterday's.
- State the data time and the sources at the bottom.
- Short: the brief must fit one phone screen; links for detail.
- Schedule it in the reader's time zone, and send an alert if the brief itself fails to run.
