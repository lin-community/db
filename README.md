# db

Pure-Lin unified database abstraction layer modeled after Go's `database/sql` and Java JDBC-lite. Built for [Lin](https://github.com/linlang-dev/lin) `>=0.20.0`.

## Features

- **Unified Value & Result Types**: `DbDialect`, `DbValue` (`Null`, `Bool`, `Int`, `Float`, `Text`, `Bytes`), `ColumnMeta`, `Row` (with O(1) column-name lookup index and linear-scan fallback for struct literals), `QueryResult`, `ExecResult`, and `DbLimits`.
- **Structured Errors**: `DbErrorKind` (`Connect`, `Auth`, `Query`, `Constraint`, `NotFound`, `TxClosed`, `ConnClosed`, `TypeMismatch`, `Timeout`, `LimitExceeded`, `InvalidConfig`, `Io`) and `DbError` preserving driver error codes / SQLSTATE.
- **Driver Trait**: `DbConn` with `self` receivers (never `var self`), guarding mutable connection state behind boxed state and capacity-1 `Channel[Bool]` semaphores.
- **Transactions & Savepoints**: `Tx` (`Query`, `Exec`, `QueryBuilt`, `ExecBuilt`, `Savepoint`, `ReleaseSavepoint`, `RollbackTo`, `Commit`, `Rollback`). Post-commit `Rollback` is a safe no-op; savepoint identifiers are strictly validated against `[A-Za-z_][A-Za-z0-9_]{0,63}`.
- **High-Level `Database` Handle**: `FromDriver`, `Query`, `Exec`, `QueryBuilt`, `ExecBuilt`, and `WithTx` (auto-commit on `.Ok`, auto-rollback on `.Err` or panic via `recover`, lock-free callback execution).
- **Driver-Inverted Architecture (since `0.2.0`)**:
  - `db` only depends on `lin-community/sql-builder` (`sql_builder.BuiltSql` & `SqlParam` conversion with exact pre-allocation) and never pulls concrete network drivers or TLS stacks into downstream consumers.
  - Concrete drivers (`lin-community/mysql >=0.3.0`, `lin-community/postgres >=0.3.0`, or custom drivers) implement `db.DbConn` and expose `OpenDatabase(...)` / `WrapPool(...)` backed by `db.Database.FromDriver`.
- **Built-in `MockDriver`**: Thread-safe deterministic in-memory driver for offline unit tests, concurrency tests, and benchmarks.

## Installation

Add `db` to `lin.toml`:

```toml
[dependencies]
"lin-community/db" = ">=0.2.0"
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

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on `Lin 0.20.2` (`aarch64-macos`, uncontended):

| Benchmark | Median | Mean | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchConvertParams100` | `20.4 us` | `20.1 us` | `2.7 KB` | `2` |
| `BenchRowLookupByName1k` | `841.4 us` | `863.6 us` | `0 B` | `0` |
| `BenchQueryBuiltMock100Rows` | `30.6 us` | `30.3 us` | `309 B` | `8` |
| `BenchWithTxCommit` | `30.5 us` | `32.0 us` | `444 B` | `11` |

*Note*: `BenchRowLookupByName1k` executes 1,000 O(1) `Map[String, I64]` lookups with zero allocations; latency reflects `Lin 0.20.2` string-keyed map hashing overhead.

## Known Limitations

- Does not include distributed transactions (XA / 2PC) across multiple connection pools.
- Does not hard-depend on `lin-community/sqlite` (which uses FFI) in order to remain pure Lin (`pure=True`) with zero native shared-library requirements; SQLite adapters should be provided in a separate bridge package or example.
- ORM entity mapping, repository code generation, and schema migration orchestration are out of scope.
- `Row.GetInt`/`GetStr`/`GetBool`/`GetFloat`/`GetBytes` are strict and return `DbErrorKind.TypeMismatch` instead of coercing across SQL types.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
