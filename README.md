# Hi, I'm gologerke-lgtm 👋

Building zero-dependency systems software, storage engines, consensus protocols, and network tools in modern Node.js.

## Zero-Dependency `nano-*` Systems Suite

| Project | Description | Core Concepts |
| :--- | :--- | :--- |
| **[nano-fabric](https://github.com/gologerke-lgtm/nano-fabric)** | Self-healing distributed edge & storage fabric (SWIM Gossip + L7 LB + Raft KV) | Auto-discovery via UDP gossip, zero-config upstream pool, Raft failover |
| **[nano-kv-cluster](https://github.com/gologerke-lgtm/nano-kv-cluster)** | Distributed Raft-replicated Key-Value cluster over HTTP with WAL storage | Multi-port `node:http` Raft, CRC32 WAL recovery, follower-to-leader forwarding |
| **[nano-wal-db](https://github.com/gologerke-lgtm/nano-wal-db)** | Append-only Write-Ahead Log key-value store with CLI & benchmarks | IEEE 802.3 CRC32 framing, torn-write tail recovery, atomic `.tmp` compaction |
| **[nano-lsm-tree](https://github.com/gologerke-lgtm/nano-lsm-tree)** | Log-Structured Merge-Tree storage engine | Sorted MemTable, double-hashed Bloom filters, sparse-indexed SSTables, compaction |
| **[nano-raft-lite](https://github.com/gologerke-lgtm/nano-raft-lite)** | Raft consensus state machine & deterministic fault simulator | Leader election, log replication, network partition healing, split-brain rollback |
| **[nano-resp-server](https://github.com/gologerke-lgtm/nano-resp-server)** | Redis-compatible RESP2 TCP server & streaming wire parser | Fragment-safe RESP2 codec, TTL keys, Lists, Hashes, Pub/Sub over `node:net` |
| **[nano-trace-otel](https://github.com/gologerke-lgtm/nano-trace-otel)** | W3C Trace Context distributed tracer & ASCII waterfall visualizer | `traceparent` propagation, `AsyncLocalStorage` spans, HTTP middleware |
| **[nano-dns-server](https://github.com/gologerke-lgtm/nano-dns-server)** | RFC 1035 binary DNS codec & caching UDP resolver | `0xC0` pointer decompression, wildcard zones, TTL cache, UDP forwarding |
| **[nano-tls-proxy](https://github.com/gologerke-lgtm/nano-tls-proxy)** | SNI-inspecting TCP/TLS passthrough proxy & stream router | Raw TLS `ClientHello` SNI parsing, wildcard routing, lossless byte replay |
| **[nano-load-balancer](https://github.com/gologerke-lgtm/nano-load-balancer)** | Layer-7 HTTP Reverse Proxy & Load Balancer | Round-robin, weighted, least-connections, consistent hash ring, `/health` probing |
| **[nano-cron-scheduler](https://github.com/gologerke-lgtm/nano-cron-scheduler)** | 5/6-field Cron parser & resilient async job runner | `nextRun()` solver, overlap locking, exponential retry backoff, jitter |
| **[nano-http-router](https://github.com/gologerke-lgtm/nano-http-router)** | Radix-Tree HTTP router & composable onion middleware server | Priority prefix tree (`static > :param > *wildcard`), `405 Allow`, JSON helpers |
| **[nano-circuit-breaker](https://github.com/gologerke-lgtm/nano-circuit-breaker)** | Fault-tolerance library with Circuit Breaker & Bulkhead limiter | `CLOSED/OPEN/HALF_OPEN` sliding window, per-call timeouts, semaphore queue |
| **[nano-rate-limiter](https://github.com/gologerke-lgtm/nano-rate-limiter)** | Multi-algorithm rate limiter & HTTP 429 middleware | Token Bucket, Sliding Window Counter, GCRA theoretical arrival time |
| **[nano-actor-mesh](https://github.com/gologerke-lgtm/nano-actor-mesh)** | Actor Model runtime with isolated mailboxes & supervision trees | Sequential mailbox draining, `tell()`/`ask()`, `ONE_FOR_ONE` & `ONE_FOR_ALL` restart budgets |
| **[nano-gossip-cluster](https://github.com/gologerke-lgtm/nano-gossip-cluster)** | SWIM epidemic gossip membership & UDP failure detector | `ALIVE/SUSPECT/DEAD` probes, indirect `PING_REQ`, incarnation refutation |
