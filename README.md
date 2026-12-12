# Hi, I'm Collokim (`@gologerke-lgtm`) 👋

**Backend Systems & Node.js Infrastructure Developer** based in Nairobi, Kenya.  
I build fast, lightweight, **zero-dependency** Node.js CLI utilities, reverse proxies, distributed primitives, and Linux/Android developer tooling engineered for high throughput and zero supply-chain bloat.

---

## 🚀 Zero-Dependency Infrastructure & Ops CLI Suite (7 Tools)

Production-tested CLI utilities built purely on native Node.js APIs (`node:http`, `node:crypto`, `node:fs`, `node:net`, `node:test`):

| Tool | Description | Verified Benchmark | Repository |
| :--- | :--- | :--- | :--- |
| **EnvShield (`v1.1.0`)** | `.env` auditor, `.env.example` generator, secret leak scanner & Git pre-commit hook | Instant zero-dep scan | `gologerke-lgtm/envshield` |
| **NanoGate (`v1.0.0`)** | Reverse-proxy API gateway, token-bucket rate limiter & HMAC-SHA256 webhook verifier | **2,428,917 ops/sec** limiter · **86,278 ops/sec** HMAC | `gologerke-lgtm/nanogate` |
| **NanoCron (`v1.0.0`)** | 5-field cron expression scheduler & exponential-backoff retry daemon | Duplicate-tick safe · zero deps | `gologerke-lgtm/nanocron` |
| **NanoLog (`v1.0.0`)** | Structured NDJSON/plain-text log tailer, sliding-window error spike detector & webhook alerts | Log-rotation safe byte tailer | `gologerke-lgtm/nanolog` |
| **NanoKV (`v1.0.0`)** | Persistent append-only log (AOF) key-value store & TTL cache engine with atomic compaction | **365,581 GET ops/sec** · **135,148 SET ops/sec** | `gologerke-lgtm/nanokv` |
| **NanoPulse (`v1.0.0`)** | HTTP/TCP uptime monitor, latency percentile tracker (`p50`/`p95`/`p99`) & outage alerter | **2,395 ops/sec** (1K-sample window) | `gologerke-lgtm/nanopulse` |
| **NanoQueue (`v1.0.1`)** | Persistent binary-search priority job queue, worker concurrency pool & dead-letter queue (DLQ) | **14,884 jobs/sec** (with UUID + TTL) | `gologerke-lgtm/nanoqueue` |

> 📦 **Pre-Built Release Bundles & Commercial Licenses:** Available on **Momentum Labs on Whop** (`whop.com`) — including **EnvShield CLI**, **NanoGate**, and the 7-in-1 Zero-Dependency Node.js Ops Suite (`v4.0.0`).

---

## ⚙️ Core Systems & Distributed Primitives (Zero Dependencies)

- **`nano-http`** — Lightweight HTTP router and middleware engine built on `node:http`.
- **`nano-jwt`** — Constant-time HMAC JSON Web Token signer and verifier (`node:crypto`).
- **`nano-pool`** — Bounded async resource and worker connection pool with queue backpressure.
- **`nano-saga`** — Distributed transaction orchestrator with automatic compensating rollbacks.
- **`nano-merkle`** — Cryptographic Merkle tree builder and inclusion proof verifier.
- **`nano-state`** — Deterministic finite-state machine engine with guarded transitions.
- **`nano-regex`** — Composable regular expression builder and input sanitizer.

---

## 📱 Android & Systems Tooling

- **`android-dev-bridge`** — Zero-dependency Android `boot.img` validator, Fastboot staging tool, and `AVB0` (`vbmeta`) rollback index inspector (`25/25` unit & CLI tests passing).
