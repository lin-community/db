# db

[English](README.md) | 简体中文

纯 Lin 实现的统一数据库抽象层，对标 Go `database/sql` 与 Java JDBC-lite，面向 [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`。

## 核心能力

- **统一值与结果类型**：提供 `DbDialect`、`DbValue`（`Null`/`Bool`/`Int`/`Float`/`Text`/`Bytes`）、`ColumnMeta`、`Row`（内置 O(1) 列名索引，同时兼容空索引结构体字面量的线性回退）、`QueryResult`、`ExecResult` 与分配前安全预算 `DbLimits`。
- **结构化错误体系**：`DbErrorKind` 覆盖 `Connect`、`Auth`、`Query`、`Constraint`、`NotFound`、`TxClosed`、`ConnClosed`、`TypeMismatch`、`Timeout`、`LimitExceeded`、`InvalidConfig` 与 `Io`，`DbError` 保留底层驱动错误码或 SQLSTATE。
- **统一的 `DbConn` Trait**：所有方法统一采用 `self` 接收者（禁用 `var self`），具体实现将可变状态放入堆箱 `^T` 并配合容量为 1 的 `Channel[Bool]` 信号量保护。
- **事务与保存点（`Tx`）**：支持 `Query`、`Exec`、`QueryBuilt`、`ExecBuilt`、`Savepoint`、`ReleaseSavepoint`、`RollbackTo`、`Commit` 与 `Rollback`。`Commit` 后再调用 `Rollback` 为安全 no-op；保存点名称严格校验 `[A-Za-z_][A-Za-z0-9_]{0,63}` 以防 SQL 注入。
- **高层 `Database` 句柄**：提供 `FromDriver`、`FromPool`、`Query`、`Exec`、`QueryBuilt`、`ExecBuilt`、`WithConn`、`WithTx`（`.Ok` 自动提交，`.Err` 或 panic 经 `recover` 捕获后自动回滚并重抛，用户回调全程在锁外执行）、`Pool`、`PoolStats` 与 `Close`。
- **有界线程安全连接池（`ConnectionPool`）**：支持 `PoolConfig`（`maxOpen`/`maxIdle`/`idleTimeoutMs`/`maxLifetimeMs`/`acquireTimeoutMs`/`healthCheckOnAcquire`）、无忙等 FIFO 等待交接、空闲与最大寿命驱逐、取出前健康检查（默认 `SELECT 1` 或自定义校验钩子）、RAII `PooledConn` / `WithConn` / `WithTx`、实时 `PoolStats` 指标与优雅 `Close()`。
- **依赖倒置架构（自 `0.2.0` 起）**：
  - `db` 仅依赖 `lin-community/sql-builder`（预分配转换 `sql_builder.BuiltSql` 与 `SqlParam`），不反向硬依赖具体网络驱动或 TLS 栈。
  - 具体数据库驱动（`lin-community/mysql >=0.3.0`、`lin-community/postgres >=0.3.0` 或自定义驱动）实现 `db.DbConn` 并通过 `db.Database.FromDriver` 提供 `OpenDatabase(...)` / `WrapPool(...)`。
- **内置 `MockDriver`**：线程安全的确定性内存模拟驱动，支持 100% 离线单元测试、并发 `--race` 验证与基准测试。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/db" = "0.2.2"
```

## 快速上手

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

## 连接真实数据库池

自 `0.2.0` 起，具体数据库驱动适配器已下沉至各驱动包，应用只需按需引入所用驱动：

```lin
import db
import mysql
import postgres

// MySQL（依赖 lin-community/mysql >=0.3.0，需支持 HAS_NET）
let mysqlDb: db.Database = try mysql.OpenDatabase("mysql://user:pass@127.0.0.1:3306/app", 8, 4)

// PostgreSQL（依赖 lin-community/postgres >=0.3.0，需支持 HAS_NET）
let pgDb: db.Database = try postgres.OpenDatabase("postgres://user:pass@127.0.0.1:5432/app", 8, 4)
```

## 性能基线（Performance Baselines）

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`，无并发争抢）下执行 `lin bench . --samples 5 --time 200ms` 实测结果：

| 基准用例 | `0.2.1` 基线 | `0.2.2` 优化后 | 加速比 | B/op | allocs/op |
|---|---:|---:|---:|---:|---:|
| `BenchRowLookupByName1k` | `70.6 us` | `24.0 us` | `2.94x` | `0 B` | `0` |
| `BenchPoolAcquireRelease` | `244.4 ns` | `203.2 ns` | `1.20x` | `0 B` | `0` |
| `BenchWithTxCommit` | `2.3 us` (`450 B`) | `2.0 us` | `1.15x` | `384 B` | `11` |
| `BenchConvertParams100` | `1.9 us` | `1.7 us` | `1.12x` | `2.7 KB` | `2` |
| `BenchQueryBuiltMock100Rows` | `1.5 us` (`305 B`) | `1.4 us` | `1.07x` | `272 B` | `8` |
| `BenchPoolWithConn` | `262.7 ns` | `245.9 ns` | `1.07x` | `0 B` | `0` |

## 已知限制（Known Limitations）

- 不包含跨连接池分布式事务（XA / 2PC）。
- 为保持纯 Lin 属性（`pure=True`）及跨平台零 `.dll`/`.so` 依赖，本包不硬依赖基于 FFI 的 `lin-community/sqlite`；SQLite 适配应由独立桥接包或示例提供。
- 不包含 ORM 实体映射、代码生成或迁移执行器。
- `Row.GetInt`/`GetStr`/`GetBool`/`GetFloat`/`GetBytes` 采用严格类型匹配，遇到类型不符或 `NULL` 时返回 `DbErrorKind.TypeMismatch`，不做隐式转换。

## 许可证

本项目基于 [Apache License, Version 2.0](LICENSE) 开源。
