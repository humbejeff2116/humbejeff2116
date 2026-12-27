# Humbe Jeffrey

**Senior Backend Engineer | Founder, [KoboSync](https://kobosync.com)**

I build financial backends that stay correct when things fail: webhooks arrive twice, workers crash mid-job and replicas fall behind. 7+ years of software engineering, mainly in TypeScript and Node.js.

## What I'm building

- **[KoboSync](https://kobosync.com):** Reconciles Paystack, Flutterwave and Monnify payments into Google Sheets, Xero and QuickBooks, with VAT tracking and PDF receipts.
- **ClauseGuard:** Contract review using semantic diffing and LLMs.
- **LiveTutor:** AI math tutor that keeps speech in sync with rendered notation.

## Selected code

**[ledger-flow](https://github.com/humbejeff2116/ledger-flow):** Order, payment and settlement pipeline on PostgreSQL and BullMQ.
- No dual writes: state changes and events commit in one transaction (outbox).
- Crash recovery: `SKIP LOCKED` claims with leases and fencing tokens.
- Failure handling: jittered backoff, dead-letter replay, circuit breaker.
- Correctness: double-entry ledger with invariant checks, lag-aware replica reads.

**[job-orchestrator](https://github.com/humbejeff2116/job-orchestrator):** Job runner built only on Node.js core modules: worker-thread pool, crashed-worker replacement, append-only state log.

## Stack

TypeScript · Go · Node.js · Next.js · PostgreSQL · Redis · Docker

## Contact

[LinkedIn](https://linkedin.com/in/humbe-jeffrey) · [X](https://x.com/jeff__codes) · [Email](mailto:humbejeff2116@gmail.com)
