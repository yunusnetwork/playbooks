# playbooks

Ten Claude Code skills (`SKILL.md` playbooks) from two real systems: a dictionary and speech pipeline for a low-resource
language (vision-LLM digitisation, rented-GPU training, automatic quality gates), and an operations platform for a small AI
consultancy (CRM, booking, transcript and document automations).

Each skill holds what was learned in practice, including the failures that led to the rule.

| Skill | Use it when |
|---|---|
| [digitize-scanned-book](skills/digitize-scanned-book/SKILL.md) | OCR / transcribe / parse a scanned book, printed or handwritten |
| [pilot-then-batch](skills/pilot-then-batch/SKILL.md) | an LLM job big enough that its cost matters |
| [rented-gpu-run](skills/rented-gpu-run/SKILL.md) | training or batch inference on a cloud GPU |
| [automatic-judges](skills/automatic-judges/SKILL.md) | too many machine outputs for a human to check one by one |
| [verified-synthetic-data](skills/verified-synthetic-data/SKILL.md) | data is scarce and "let the LLM generate more" comes up |
| [automation-drift-audit](skills/automation-drift-audit/SKILL.md) | "what automations do we have, and are they running?" |
| [webhook-hardening](skills/webhook-hardening/SKILL.md) | writing or reviewing a webhook that triggers work or an agent |
| [idempotent-pollers](skills/idempotent-pollers/SKILL.md) | a job that checks every N minutes and updates records |
| [interview-to-report](skills/interview-to-report/SKILL.md) | stakeholder interviews that must become an audit or SOW |
| [ops-daily-brief](skills/ops-daily-brief/SKILL.md) | a morning digest from calendar, tasks, bank and pipeline |

## Install

Copy a skill folder into `~/.claude/skills/` (all projects) or `.claude/skills/` in a repository:

```
git clone https://github.com/yunusnetwork/playbooks
cp -r playbooks/skills/pilot-then-batch ~/.claude/skills/
```

Claude Code loads a skill when its description matches the task. The files are plain Markdown, so they also work as
checklists for people.

Code for the digitisation skills: [pagewise](https://github.com/yunusnetwork/pagewise).

MIT licence.
