# Hi, I'm gologerke-lgtm 👋

Building zero-dependency systems software, storage engines, consensus protocols, and network tools in modern Node.js.

## Zero-Dependency `nano-*` Systems Suite

| Project | Description | Core Concepts |
| :--- | :--- | :--- |
| **[nano-wal-db](https://github.com)** | Append-only Write-Ahead Log key-value store with CLI & benchmarks | IEEE 802.3 CRC32 framing, torn-write tail recovery, atomic `.tmp` compaction |
| **[nano-lsm-tree](https://github.com)** | Log-Structured Merge-Tree storage engine | Sorted MemTable, double-hashed Bloom filters, sparse-indexed SSTables, compaction |
| **[nano-raft-lite](https://github.com)** | Raft consensus state machine & deterministic fault simulator | Leader election, log replication, network partition healing, split-brain rollback |
| **[nano-dns-server](https://github.com)** | RFC 1035 binary DNS codec & caching UDP resolver | `0xC0` pointer decompression, wildcard zones, TTL cache, UDP forwarding |
| **[nano-cron-scheduler](https://github.com)** | 5/6-field Cron parser & resilient async job runner | `nextRun()` solver, overlap locking, exponential retry backoff, jitter |
