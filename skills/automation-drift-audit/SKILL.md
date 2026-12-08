---
name: automation-drift-audit
description: Audit a company's automations (server jobs, webhooks, Make/Zapier/n8n scenarios, SaaS native rules, AI agent workflows) against the registry or documentation that claims to describe them, and report drift. Use when asked "what automations do we have", "is everything running", or before changing an automation stack.
---

# Automation drift audit

Documentation of automations goes stale silently. The audit compares **what is written** with **what is live**, from
the live systems themselves.

## 1. Enumerate every place an automation can live

- Server: scheduled jobs (cron, systemd timers, in-process schedulers), long-running services, their unit status
  (enabled? running under the supervisor, or started by hand?), and their logs.
- Inbound webhooks: every route in the code, and on the **sender** side every webhook each SaaS has registered (booking
  tools, meeting recorders, forms, payment providers). A sender may still point at a retired receiver.
- iPaaS: every scenario/zap/flow with on/off state, last run, error count.
- SaaS native automations (CRM rules, project-tool automations), cloud scheduled tasks, agent workflows/prompts that
  "do X after Y" without a scheduler.
- Secrets the automations expect: present or missing (do not print values).

## 2. Compare with the registry

For each item: registered? state matches? schedule matches? owner? last real activity? Classify as
**matches / drift (state or schedule differs) / unregistered / registered but not found / instruction-only (no
scheduler exists)**.

## 3. Read silence correctly

Many pollers log only when they act or fail. Before calling something dead, check whether its input source had anything
to act on (e.g. no new bookings since date X explains quiet reminders). Recommend a heartbeat line per run so silence
and death look different next time.

## 4. Report

Order by risk: security (unsigned webhooks that can trigger agent runs, missing secrets), unsupervised processes, money,
then drift and missing registry rows. For each: evidence, impact, the fix, and whether you can do it. Change nothing
without the owner's go; the audit itself is read-only.

## 5. Fix the registry from reality

The registry should be generated or at least checked by a script that queries the live systems, not hand-edited.
