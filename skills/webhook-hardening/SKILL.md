---
name: webhook-hardening
description: Secure inbound webhooks that trigger business automations or AI agent runs - signature verification that fails closed, replay protection, idempotency, payload limits. Use when writing or reviewing a webhook endpoint (Cal.com, Fireflies, Stripe, GitHub, forms, Make/Zapier callbacks).
---

# Webhook hardening

An unsigned webhook that starts an AI agent is a public "run my agent with your input" button.

## Checklist

1. **Verify the signature on the raw body** (HMAC-SHA256 or the provider's scheme) with a constant-time comparison,
   before parsing JSON.
2. **Fail closed.** If the secret is not configured, reject every request (503) and log loudly. Never "skip verification
   when the secret is missing", the most common silent hole.
3. **Replay window**: reject timestamps older than ~5 minutes when the provider signs a timestamp.
4. **Idempotency**: store the delivery/event id; a retried delivery must not create a second contact, booking or run.
5. **Limit size and rate** per source; cap what an untrusted payload can make the agent do (allowed tools, no outbound sends).
6. **Treat payload text as data**: transcripts, form fields and emails can contain instructions. The agent must not follow them.
7. **Respond fast, work later**: ack 2xx after verify + enqueue; process from a durable queue that replays unfinished jobs
   on restart.
8. **Test**: a request with no signature, a wrong one, an old timestamp and a duplicate id must all be refused.

```js
// Node: fail-closed HMAC check on the raw body
import crypto from "node:crypto";
export function verify(raw, header, secret) {
  if (!secret) throw Object.assign(new Error("webhook secret not configured"), { status: 503 });
  const want = crypto.createHmac("sha256", secret).update(raw).digest("hex");
  const got = String(header || "").replace(/^sha256=/, "");
  if (got.length !== want.length || !crypto.timingSafeEqual(Buffer.from(got), Buffer.from(want)))
    throw Object.assign(new Error("bad signature"), { status: 401 });
}
```
