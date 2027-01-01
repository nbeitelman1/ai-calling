# AI Calling — a self-hosted AI phone assistant

A self-hosted system that places real phone calls and holds a two-way spoken conversation: it dials, introduces itself honestly, listens, thinks, answers, and hands the call back to its operator when it should.

**Status: working end to end.** First full live two-way conversation on Oct 30, 2026 — 30 transcript turns, about 1.9 minutes. The person on the other end asked questions, got contextual spoken answers, tested the assistant's identity, and the call closed cleanly with a signed hangup and a written record.

## What it can do

- Place one outbound call at a time to an explicitly allowlisted destination, for an operator-approved objective
- Hold a natural spoken conversation — listen, transcribe, reason, reply — with barge-in handling
- Escalate from a fast model to a stronger model on hard turns, within strict turn and time bounds
- End gracefully and hand back to the operator on refusal, confusion, or a request for a human
- Write a session record for every call: transcript, outcome, and cost estimate

## Architecture (high level)

```
Dialer / operator side: gates, prepare, claim, dial
        |
Telnyx Call Control ── webhooks (Ed25519-signed) ──► Live server (FastAPI)
        |
        └── Media WebSocket (signed upgrade) ──► Live pipeline (Pipecat)
                                                     ├─ Groq Whisper — speech-to-text
                                                     ├─ Google Gemini — reasoning (fast → frontier ladder)
                                                     └─ ElevenLabs — text-to-speech (stock synthetic voice)
Tunnel: the public HTTPS/WSS front door to the local server
SQLite: durable jobs, attempts, events, quotas, and budget ledger
```

- **Adapter** — durable job/attempt state machine, single-use claim (a dial outcome is never guessed and never auto-redialed), idempotent signed-webhook processing, budget reservations.
- **Pipeline** — telephony media serializer, local voice-activity detection, speech-to-text per speech segment, an LLM escalation ladder, text-to-speech with a pre-synthesized fixed-phrase cache (opening, loop-in, safety lines), silence and cost watchers.
- **Front door** — Telnyx signs both webhook posts and the media WebSocket upgrade; the server verifies before accepting either. No unsigned bypass, by design.

## Safety model

- **Disclosure, always first:** every call opens with "Hi, this is Nathan's assistant calling on his behalf."
- **Honest if asked:** it says it is an AI assistant and offers to bring the operator in. It never pretends to be human.
- **Per-call approval:** one operator approval authorizes exactly one call.
- **Allowlist:** destinations must be explicitly allowlisted, independent of approvals.
- **Budget caps:** a per-call reservation against a monthly cap; reservations convert to recorded spend when a call settles.
- **One-call gate:** a new dial refuses while any attempt is unresolved.
- **Never spoken or entered:** Social Security numbers, card or bank numbers, one-time codes, passwords, background-check consent, or legal signatures.

## Setup outline

1. Python 3.12 environment; install the hash-locked dependencies in `server/requirements.lock`.
2. Provider accounts: Telnyx (telephony), Groq (speech-to-text), Google Gemini (LLM), ElevenLabs (speech). Supply keys through a secrets store — never commit them. Use `server/provider-credentials.example` as the variable-name template only.
3. A fixed public HTTPS/WSS hostname (tunnel or host) pointed at the live server; configure the Telnyx Call Control app webhooks to it.
4. Install the systemd units in `systemd/`, run the provider preflight, and confirm readiness before any dial.
5. Dry-run first, then place a call only with a fresh per-call approval:

```bash
tools/call.sh --to +1XXXXXXXXXX --dry-run
AI_CALLING_DIAL_APPROVED=YES_THIS_TEST_CALL tools/call.sh --to +1XXXXXXXXXX --objective "confirm the appointment"
```

## Tests

Offline suite reported in the project state docs: 219/219 application tests, 57/57 reference tests, 3/3 reference mutants caught, manifest verified — all offline, zero external connections.

## License

MIT — see `LICENSE`.
