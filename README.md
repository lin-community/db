# db

English | [简体中文](README.zh-CN.md)

Pure-Lin unified database abstraction layer modeled after Go's `database/sql` and Java JDBC-lite. Built for [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`.

## Features

- **Unified Value & Result Types**: `DbDialect`, `DbValue` (`Null`, `Bool`, `Int`, `Float`, `Text`, `Bytes`), `ColumnMeta`, `Row` (with O(1) column-name lookup index and linear-scan fallback for struct literals), `QueryResult`, `ExecResult`, and `DbLimits`.
- **Structured Errors**: `DbErrorKind` (`Connect`, `Auth`, `Query`, `Constraint`, `NotFound`, `TxClosed`, `ConnClosed`, `TypeMismatch`, `Timeout`, `LimitExceeded`, `InvalidConfig`, `Io`) and `DbError` preserving driver error codes / SQLSTATE.
- **Driver Trait**: `DbConn` with `self` receivers (never `var self`), guarding mutable connection state behind boxed state and capacity-1 `Channel[Bool]` semaphores.
- **Transactions & Savepoints**: `Tx` (`Query`, `Exec`, `QueryBuilt`, `ExecBuilt`, `Savepoint`, `ReleaseSavepoint`, `RollbackTo`, `Commit`, `Rollback`). Post-commit `Rollback` is a safe no-op; savepoint identifiers are strictly validated against `[A-Za-z_][A-Za-z0-9_]{0,63}`.
- **High-Level `Database` Handle**: `FromDriver`, `FromPool`, `Query`, `Exec`, `QueryBuilt`, `ExecBuilt`, `WithConn`, `WithTx` (auto-commit on `.Ok`, auto-rollback on `.Err` or panic via `recover`, lock-free callback execution), `Pool`, `PoolStats`, and `Close`.
- **Bounded `ConnectionPool`**: Thread-safe, `--race`-clean connection pool with `PoolConfig` (`maxOpen`, `maxIdle`, `idleTimeoutMs`, `maxLifetimeMs`, `acquireTimeoutMs`, `healthCheckOnAcquire`), zero-busy-spin FIFO waiter handoff, idle & lifetime eviction, pre-checkout health checks (default `SELECT 1` ping or custom hook), RAII `PooledConn` / `WithConn` / `WithTx`, live `PoolStats`, and graceful `Close()`.
- **Driver-Inverted Architecture (since `0.2.0`)**:
  - `db` only depends on `lin-community/sql-builder` (`sql_builder.BuiltSql` & `SqlParam` conversion with exact pre-allocation) and never pulls concrete network drivers or TLS stacks into downstream consumers.
  - Concrete drivers (`lin-community/mysql >=0.3.0`, `lin-community/postgres >=0.3.0`, or custom drivers) implement `db.DbConn` and expose `OpenDatabase(...)` / `WrapPool(...)` backed by `db.Database.FromDriver`.
- **Built-in `MockDriver`**: Thread-safe deterministic in-memory driver for offline unit tests, concurrency tests, and benchmarks.

## Installation

Add `db` to `lin.toml`:

```toml
[dependencies]
"lin-community/db" = "0.2.5"
```

## Quick Start

```lin
import db
import sql_builder

fun Example() -> Unit ! db.DbError {
	let mock = db.MockDriver.New(.Postgres)
	let connDb = mock.Database()

	mock.PushResult(db.QueryResult{
		columns: [db.ColumnMeta.New("id", "bigint"), db.ColumnMeta.New("name", "text")]
		rows: [db.Row.New(
			[db.ColumnMeta.New("id", "bigint"), db.ColumnMeta.New("name", "text")],
			[db.DbValue.Int(1), db.DbValue.Text("alice")],
		)]
		rowsAffected: 1
	})

	let built = match sql_builder.SelectBuilder.New()
		.From("users")
		.Columns(["id", "name"])
		.Where(sql_builder.Cond.EqInt("id", 1))
		.Build(.Postgres) {
		.Ok(b) => b
		.Err(e) => return .Err(db.DbError.Query(e.ToString()))
	}

	let res = try connDb.QueryBuilt(built)
	let _name = try res.rows[0].GetStr("name")

	try connDb.WithTx((tx) => {
		_ = try tx.Exec("UPDATE users SET name = $1 WHERE id = $2", [.Text("bob"), .Int(1)])
		try tx.Savepoint("sp_update")
		try tx.ReleaseSavepoint("sp_update")
		.Ok(.())
	})
	.Ok(.())
}
```

## Opening Real Pools

Since `0.2.0`, driver adapters live in the concrete driver packages so applications only depend on the driver(s) they actually use:

```lin
import db
import mysql
import postgres

// MySQL via lin-community/mysql >=0.3.0 (requires network target)
let mysqlDb: db.Database = try mysql.OpenDatabase("mysql://user:pass@127.0.0.1:3306/app", 8, 4)

// PostgreSQL via lin-community/postgres >=0.3.0 (requires network target)
let pgDb: db.Database = try postgres.OpenDatabase("postgres://user:pass@127.0.0.1:5432/app", 8, 4)
```

## Performance Baselines (`Lin 0.22.0`)

Measured with `lin bench --opt speed --time 100ms --samples 3 .` on Apple Silicon (`aarch64-macos`, **Lin 0.22.0**):

| Benchmark | Median | B/op | allocs/op |
|---|---:|---:|---:|
| `BenchPoolAcquireRelease` | `152.3 ns` | `0 B` | `0` |
| `BenchPoolWithConn` | `195.5 ns` | `0 B` | `0` |
| `BenchQueryBuiltMock100Rows` | `1.5 us` | `289 B` | `9` |
| `BenchConvertParams100` | `2.2 us` | `2.7 KB` | `2` |
| `BenchWithTxCommit` | `2.2 us` | `404 B` | `12` |
| `BenchRowLookupByName1k` | `30.5 us` | `0 B` | `0` |

### Stress & Fault-Injection Verification (`0.2.5`)

- Added permanent S-tier fault-injection and concurrency regression suite (`src/db_s_fault_test.lin`) covering disconnect taint eviction, pool exhaustion timeouts, deadlock (`40P01`) / constraint (`23505`) / commit-failure / panic rollbacks, savepoint SQL-injection rejection, SQL limits, and 8-worker `--race` pool+tx+`sql_builder` concurrency.
- Standalone 62.0s `--opt speed` concurrent stress run (`aarch64-macos`, 8 workers): `20,859,757` ops (`336.4k ops/s`, `p50=7us / p95=15us / p99=44us`), `63,352 / 63,352` dialed connections closed (`0` leaks), `705,712` injected faults recovered (`0` unexpected errors, `147.80 MiB` peak RSS). (Note: 24h `x86_64-linux` soak not run on macOS.)

## Known Limitations

- Does not include distributed transactions (XA / 2PC) across multiple connection pools.
- Does not hard-depend on `lin-community/sqlite` (which uses FFI) in order to remain pure Lin (`pure=True`) with zero native shared-library requirements; SQLite adapters should be provided in a separate bridge package or example.
- ORM entity mapping, repository code generation, and schema migration orchestration are out of scope.
- `Row.GetInt`/`GetStr`/`GetBool`/`GetFloat`/`GetBytes` are strict and return `DbErrorKind.TypeMismatch` instead of coercing across SQL types.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
