# db Architecture

`lin-community/db` (`v0.2.5`, `Lin >= 0.22.0`, Apache-2.0, `[pure]`) is a pure-Lin unified database abstraction layer modeled after Go's `database/sql` and JDBC-lite, providing a driver-inverted `DbConn` trait, bounded race-free `ConnectionPool`, transactions with savepoints, `sql-builder` integration, and an offline `MockDriver`.

## 1. DAG Layering & Dependencies

External registry dependencies (strictly `[pure]`, zero FFI):
- `lin-community/sql-builder >=0.1.4` (`BuiltSql` & `SqlParam` exact-capacity conversion)

Driver-inverted dependency direction:
- `db` **never** imports concrete network or FFI drivers (`mysql`, `postgres`, `sqlite`).
- Downstream drivers (`lin-community/mysql >=0.3.0`, `lin-community/postgres >=0.3.0`, custom adapters) implement `db.DbConn` and construct `db.Database` via `Database.FromDriver` / `Database.FromPool`.

Internal acyclic module layout (`src/`):
1. **Errors & Values**: `errors.lin` (`DbErrorKind`, `DbError` preserving SQLSTATE / driver codes), `value.lin` (`DbDialect`, `DbValue`, `ColumnMeta`, `Row` with O(1) column-name lookup index + linear fallback, `QueryResult`, `ExecResult`, `DbLimits`).
2. **Driver Contract & Statements**: `driver.lin` (`DbConn` trait with `self` receivers), `stmt.lin` (prepared statement & `sql_builder.BuiltSql` parameter conversion).
3. **Transactions & Savepoints**: `tx.lin` (`Tx` with `Query`, `Exec`, `QueryBuilt`, `ExecBuilt`, `Savepoint`, `ReleaseSavepoint`, `RollbackTo`, `Commit`, `Rollback`).
4. **Bounded Connection Pool**: `pool.lin`, `pool_ops.lin`, `pool_sync.lin`, `pool_sync_single.lin` (`PoolConfig`, `ConnectionPool`, `PooledConn`, `PoolStats`, FIFO waiter handoff without busy-spinning, idle/max-lifetime eviction, pre-checkout health ping, disconnect taint eviction, graceful `Close()`).
5. **High-Level Facade & Test Driver**: `database.lin` (`Database.FromDriver`, `Database.FromPool`, `WithConn`, `WithTx`, `Pool`, `PoolStats`, `Close`), `mock_driver.lin` (thread-safe deterministic `MockDriver`).

## 2. Core Contracts & Invariants

- **`self`-Receiver Trait Safety**: `DbConn` methods take `self` (never `var self`), so concurrent callers guard mutable state internally without aliasing races.
- **Strict Type Accessors**: `Row.GetInt`, `GetStr`, `GetBool`, `GetFloat`, and `GetBytes` never silently coerce across mismatched SQL types; they return `DbErrorKind.TypeMismatch`.
- **Transaction & Savepoint Safety**: `Database.WithTx` auto-commits on `.Ok`, auto-rolls back on `.Err` or recovered panic (executing user callbacks outside pool locks), and treats post-commit `Rollback` as a safe no-op.
- **Zero-Alloc Pool & Row Hot Paths**: `PoolAcquireRelease` (`152.3 ns`), `PoolWithConn` (`195.5 ns`), and `RowLookupByName1k` (`30.5 us`) execute at `0 B/op`, `0 allocs/op` on `Lin 0.22.0 --opt speed`.

## 3. Failure Degradation & Security Boundaries

- **Savepoint SQL-Injection Guard**: Savepoint names are strictly validated against `[A-Za-z_][A-Za-z0-9_]{0,63}` before emitting `SAVEPOINT` / `RELEASE SAVEPOINT` / `ROLLBACK TO SAVEPOINT`.
- **Pool Exhaustion & Poisoned Connection Eviction**: `acquireTimeoutMs` fails closed with `DbErrorKind.Timeout`; broken/disconnected connections are tainted and discarded rather than returned to the idle pool, decrementing open counts cleanly (`0` connection leaks).
- **S-Tier Fault & Concurrency Suite**: Permanent `db_s_fault_test.lin` and `db_torture_test.lin` plus a 62.0s 8-worker `--opt speed` stress run (`20.86M` ops, `63,352/63,352` connections closed, `705,712` injected faults recovered, `0` leaks on `aarch64-macos`).

## 4. Explicit Non-Goals

- **Distributed Transactions (XA / 2PC)**: Multi-pool two-phase commit is out of scope.
- **SQLite FFI Dependency**: `db` intentionally omits `lin-community/sqlite` (FFI) to remain 100% `[pure]`.
- **ORM & Migrations**: Entity mapping, codegen, and schema migrations live in `lin-community/orm`.
