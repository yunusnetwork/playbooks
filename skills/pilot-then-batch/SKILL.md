---
name: pilot-then-batch
description: Run any large LLM job (thousands of pages, sentences, files) with a measured pilot, a cost forecast the user approves, and a resumable half-price batch run. Use before spending more than a few dollars on API calls, or when asked "how much will this cost".
---

# Pilot, forecast, then batch

## Pilot

1. **Sample spread, not first-N.** Take items from the start, middle and end (`items[round(i*(n-1)/(k-1))]`). First pages are
   front matter; last pages are indexes; both cost differently from the body.
2. **Log real tokens per call** from the response's usage block (input, output, and thinking tokens, which are billed
   as output).
3. **Compare variants on the same sample** when there is a real choice (model, image size, thinking level, prompt with or
   without examples). Score each against something independent: a held-out human answer, a reference text, a second
   system. Do not score a model with itself.
4. **Look at the output.** Make a local HTML page: input crop/text, old result, new result, differences highlighted.

## Forecast

`per_item = pilot_cost / pilot_items`. Report: live total, batch total (half), expected wall time, and what the pilot
showed in quality. Ask before spending. Typical surprises found this way:

- thinking "medium" cost more than "default" and was not better; "low" was close enough at zero thinking tokens
- per-line crops cost 6x halves for the same accuracy
- a cheaper model at a quarter of the price returned 10% of the useful fixes: not cheaper per useful fix

## Batch

- One JSONL per job (~150 large requests or a few thousand small), each line `{"key": ..., "request": ...}`.
- Write the job id to a state file **before** starting the next upload. A crash must never lose a paid job.
- `collect` skips finished jobs, `submit` skips queued keys, so both can be run any number of times.
- Keep per-key results; apply them with the same code path as live results (one `apply` function, two callers).
- 402 / "prepaid credit depleted": stop cleanly, tell the user, resume later. 429/5xx: back off and retry.

## After

Report actual vs forecast cost, and quality numbers from the gate (accepted / rejected / why).

Library: https://github.com/yunusnetwork/pagewise (`ledger`, `gemini.Batch`)
