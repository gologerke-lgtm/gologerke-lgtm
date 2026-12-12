# Hi, I'm Collokim (`@gologerke-lgtm`) 👋

**Backend Systems & Node.js Infrastructure Developer** based in Nairobi, Kenya.  
I build fast, lightweight, **zero-dependency** Node.js CLI utilities, reverse proxies, storage engines, distributed primitives, and Linux/Android developer tooling engineered for high throughput and zero supply-chain bloat.

---

## 🚀 Zero-Dependency Infrastructure, Developer & Ops Suite (10 Tools)

Production-tested tools built purely on native Node.js APIs (`node:http`, `node:crypto`, `node:sqlite`, `node:fs`, `node:net`, `node:test`):

| Tool | Description | Verified Benchmark | Repository |
| :--- | :--- | :--- | :--- |
| **NanoBench (`v1.0.0`)** | Statistical micro-benchmark runner (`mean`, `p50`, `p95`, `p99`) & heap memory profiler | **14,079,886 ops/sec** (`71 ns` mean) | `gologerke-lgtm/nanobench` |
| **NanoGate (`v1.0.0`)** | Reverse-proxy API gateway, token-bucket rate limiter & HMAC-SHA256 webhook verifier | **2,428,917 ops/sec** limiter · **86,278 ops/sec** HMAC | `gologerke-lgtm/nanogate` |
| **NanoKV (`v1.0.0`)** | Persistent append-only log (AOF) key-value store & TTL cache engine with atomic compaction | **365,581 GET ops/sec** · **135,148 SET ops/sec** | `gologerke-lgtm/nanokv` |
| **NanoSchema (`v1.0.0`)** | Runtime schema validator, type coercer, path error reporter & JSON Schema exporter | **140,514 objects/sec** | `gologerke-lgtm/nanoschema` |
| **NanoDocs (`v1.0.0`)** | Markdown static documentation & blog site generator with frontmatter & sidebar nav | **92,967 pages/sec** | `gologerke-lgtm/nanodocs` |
| **NanoQueue (`v1.0.1`)** | Persistent binary-search priority job queue, worker concurrency pool & dead-letter queue (DLQ) | **14,884 jobs/sec** (with UUID + TTL) | `gologerke-lgtm/nanoqueue` |
| **NanoPulse (`v1.0.0`)** | HTTP/TCP uptime monitor, latency percentile tracker (`p50`/`p95`/`p99`) & outage alerter | **2,395 ops/sec** (1K-sample window) | `gologerke-lgtm/nanopulse` |
| **EnvShield (`v1.1.0`)** | `.env` auditor, `.env.example` generator, secret leak scanner & Git pre-commit hook | Instant zero-dep AST/regex scan | `gologerke-lgtm/envshield` |
| **NanoCron (`v1.0.0`)** | 5-field cron expression scheduler & exponential-backoff retry daemon | Duplicate-tick safe · zero deps | `gologerke-lgtm/nanocron` |
| **NanoLog (`v1.0.0`)** | Structured NDJSON/plain-text log tailer, sliding-window error spike detector & webhook alerts | Log-rotation safe byte tailer | `gologerke-lgtm/nanolog` |

> 📦 **Starter Kits, Docs & Commercial Bundles:**
> - **REST API Starter Kit:** `gologerke-lgtm/nanosqlite-api` (`node:sqlite` + PBKDF2 + HS256 JWT + CRUD)
> - **Static Docs Site:** `gologerke-lgtm/nano-suite-docs` (built with `nanodocs`)
> - **Pre-Built Release Bundles:** Available on **Momentum Labs on Whop** (`whop.com`)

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
