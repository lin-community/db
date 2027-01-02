# db Roadmap

Tracks the planned evolution of `lin-community/db` (currently `v0.2.5`, `Lin >= 0.22.0`).

## Stage 1 — Current Baseline (`v0.2.x`, S-Core Completed)

- Driver-inverted pure-Lin `DbConn` trait, strict `DbValue` / `Row` / `DbLimits`, `Tx` + savepoint validation, `Database.WithTx` panic-safe rollback, `sql-builder` integration, and thread-safe `MockDriver`.
- Race-free bounded `ConnectionPool` with FIFO waiter handoff, idle/lifetime eviction, health-check ping, taint eviction, and live `PoolStats`.
- S-tier fault-injection regression suite (`src/db_s_fault_test.lin`) and 62.0s 8-worker `--opt speed` stress verification (`20.86M` ops, `63,352/63,352` connections cleanly closed, `0` leaks on `aarch64-macos`).

## Stage 2 — Streaming Cursors & Observability Hooks (`v0.3.x`)

- **Row Streaming Iterator (`RowStream`)**: Optional cursor-based row streaming API for large result sets without materializing all `Row` structs into `QueryResult.rows` at once (prerequisite: driver cursor protocol hooks in `mysql` and `postgres`).
- **Structured Query/Pool Telemetry Hooks**: Read-only observer callbacks for query latency, SQLSTATE error counts, and pool wait duration for Prometheus/OTel integration (`lin-community/metrics`, `lin-community/otel`).
- **Context / Deadline Cancellation**: Propagate per-query deadlines from `Database.Query` / `Tx.Exec` down to `DbConn` implementations.

## Stage 3 — Long-Run Linux Soak & Isolation Levels (`v0.4.x`)

- **Explicit Transaction Isolation & Read-Only Options (`TxOptions`)**: First-class `ReadCommitted`, `RepeatableRead`, `Serializable`, and `readOnly` options across `Database.WithTxOptions`.
- **24-Hour `x86_64-linux` Live-Driver Soak**: Sustained multi-worker failover soak against live PostgreSQL and MySQL instances on Linux runners.

## Quality Tier Exit Criteria (Honest Status)

| Tier | Criteria | Current Status |
| :--- | :--- | :--- |
| **A** | `fmt`/`check`/`test` (def/opt/`--race`), zero FFI (`[pure]`), `<=600L` modules, `0` breaking semver, `Lin 0.22.0` benchmarks | **Met (`0.2.5`)** |
| **S (macOS local)** | Permanent S-tier fault-injection suite + 62.0s 8-worker `--opt speed` stress report (`20.86M` ops, `0` connection leaks, `0` unexpected errors) | **Met (`0.2.5`)** |
| **S+ (24h Linux live DB)** | 24h `x86_64-linux` soak with live PostgreSQL/MySQL disconnect injection | **Planned (Stage 3)** |
