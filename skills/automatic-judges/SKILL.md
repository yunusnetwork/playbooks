---
name: automatic-judges
description: Decide automatically whether machine output (a transcription, a generated sentence, a synthetic voice clip, a model's fix) is good enough to publish or to replace what exists. Use when outputs are too many for a human to check one by one.
---

# Automatic judges and publish gates

Rule: **a new machine output replaces the old one only if an independent check says it is better.** "Independent" means
the check does not share the generator's blind spots.

## Judges that worked

| Output | Judge | Gate |
|---|---|---|
| Page transcription | share of the PDF text layer's words found in it (coverage) | replace only if coverage rises and ≥ 0.85 |
| LLM transcript of speech | a separately trained speech recogniser's hearing of the same audio | per-word same / close / different / missing; use only agreed words downstream |
| A model settling disagreements | its new words must come from one of the two readings or a dictionary | otherwise refuse the whole line |
| Synthetic speech of a word | recogniser hears the clip; compare **pronunciations** (respelling/IPA) not spellings | publish only "same" or "differs only in an unwritten vowel" |
| Generated sentence / form | every form must exist in a table, a dictionary or a printed example | otherwise do not show it |
| A model checkpoint | held-out test the model never saw, scored by the same script as the baseline | keep only if better |

## Traps

- **Self-agreement**: two runs of the same model agreeing is weak evidence.
- **Leakage**: a big model may have memorised your test set (e.g. famous texts like the Bible). Test on material it cannot know.
- **Your reference is also machine-made**: score against it, but call the number "disagreement", not "error", until
  some human-checked items exist. A 150-item hand-checked set is worth more than another metric.
- **Loose keys merge different words**: comparing without diacritics/vowels links homographs. Only match loosely when one
  candidate remains *and* the meaning fits the context.
- **Retakes**: for generative output, make several takes and let the judge pick; replace an existing item only when the
  new take scores better.

Always log decisions with reasons so a run can be audited and a threshold changed later without re-running the generator.
