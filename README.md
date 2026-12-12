# Hi, I'm Collokim (`@gologerke-lgtm`) 👋

**Backend Systems & Node.js Infrastructure Developer** based in Nairobi, Kenya.  
I build fast, lightweight, **zero-dependency** Node.js CLI utilities, reverse proxies, distributed primitives, and Linux/Android developer tooling engineered for high throughput and zero supply-chain bloat.

---

## 🚀 Zero-Dependency Infrastructure & Ops CLI Suite

Production-tested CLI utilities built purely on native Node.js APIs (`node:http`, `node:crypto`, `node:fs`, `node:test`):

| Tool | Description | Verified Benchmark | Repository |
| :--- | :--- | :--- | :--- |
| **EnvShield (`v1.1.0`)** | `.env` auditor, `.env.example` generator, secret leak scanner & Git pre-commit hook | Instant zero-dep AST/regex scan | `gologerke-lgtm/envshield` |
| **NanoGate (`v1.0.0`)** | Reverse-proxy API gateway, token-bucket rate limiter & HMAC-SHA256 webhook verifier | **2,428,917 ops/sec** limiter · **86,278 ops/sec** HMAC | `gologerke-lgtm/nanogate` |
| **NanoCron (`v1.0.0`)** | 5-field cron expression scheduler & exponential-backoff retry daemon | Duplicate-tick safe · zero deps | `gologerke-lgtm/nanocron` |
| **NanoLog (`v1.0.0`)** | Structured NDJSON/plain-text log tailer, sliding-window error spike detector & webhook alerts | Log-rotation safe byte tailer | `gologerke-lgtm/nanolog` |
| **NanoKV (`v1.0.0`)** | Persistent append-only log (AOF) key-value store & TTL cache engine with atomic compaction | **365,581 GET ops/sec** · **135,148 SET ops/sec** | `gologerke-lgtm/nanokv` |

> 📦 **Pre-Built Release Bundles & Commercial Licenses:** Available on **Momentum Labs on Whop** (`whop.com`) — including **EnvShield CLI**, **NanoGate**, and the 5-in-1 Zero-Dependency Node.js Ops Suite (`v2.0.0`).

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

---

## 🤝 Hire Me for Custom Backend & Automation Work

Need a custom Node.js REST API, webhook integration, CLI automation tool, or rapid backend bug fix?
- **GitHub:** `@gologerke-lgtm`
- **Digital Tools Store:** `whop.com`
