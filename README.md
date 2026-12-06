### Hi, I'm Bohdan Sharipov

**Software Engineer — Payments, Billing Infrastructure, Financial Ledgers & AI Systems** · San Francisco Bay Area  
[Resume](https://njoysoftware.com/resume)

I build high-integrity financial infrastructure and distributed backend systems where correctness under concurrency is non-negotiable. Over 11+ years across **Chime** (3 US patents · Payments, Invoicing & FCRA Credit Builder), **Instacart**, **Amazon FBA**, and **Scotiabank**, I've focused on money movement, ledger invariants, idempotent event processing, and fraud/dispute resilience — and I'm now applying those primitives to LLM and agentic AI monetization.

---

### Featured Work

| Project | What It Does | Stack |
|---|---|---|
| **[`token-ledger`](https://github.com/Bohdankm22/token-ledger)** | Double-entry nanodollar (`10⁻⁹ USD`) billing ledger, payment-network-style pre-flight credit holds (`HOLD → SETTLE / RELEASE`), effective-dated LLM usage metering, signed Stripe webhooks with chargeback auto-freeze, 3-way reconciliation, Python SDK + DLQ, and a Next.js live chaos console. Proven under 500-concurrency hold storms & Hypothesis property tests on PostgreSQL 16. | Python · FastAPI · PostgreSQL 16 · Next.js · TypeScript |
| **Google Summer of Code — Checker Framework** ([`checker-framework`](https://github.com/Bohdankm22/checker-framework), [`stubparser`](https://github.com/Bohdankm22/stubparser)) | Contributed to Java pluggable type-checking infrastructure and stub file parsing for compile-time verification of nullness and correctness guarantees. | Java · Compilers · Static Analysis |
| **[`FishTC`](https://github.com/Bohdankm22/FishTC)** | Hackathon project built with teammates. | Hackathon / Full-Stack |

---

### Core Technical Areas

- **Financial Infrastructure:** Double-entry accounting ledgers, authorization & capture credit holds, idempotent metering pipelines, Stripe/ACH/card rails, chargeback defense, 3-way reconciliation, ASC-606 / FCRA auditability
- **Distributed Systems & Data:** PostgreSQL concurrency (`SELECT ... FOR UPDATE`, advisory locks, isolation guarantees), Python (FastAPI, asyncio), TypeScript / React / Next.js, Go / Java / Ruby, Kafka / event-driven architectures
- **AI Systems Engineering:** Real-time token/cache/long-context metering, agentic spend-guardrails, resilient SDK wrappers with dead-letter replay
