# Research Tracker

Last Updated: 2026-12-14

| Database | Topic | Status | Source Files | Code Symbols | External References | Findings | Open Questions | Document Section |
|---|---|---|---|---|---|---|---|---|
| All | Phase 0: Environment & Recon | Validated | - | - | postgresql.org, duckdb.org, dev.mysql.com | Latest versions: PG 19, DuckDB 2.0.1 LTS, MySQL 9.7 LTS / 26.10.0.1 IR; commits recorded | None | RESEARCH_PLAN.md |
| PostgreSQL | 1-3: History & Philosophy | Validated | `configure.ac`, `main.c` | `main`, `PostmasterMain` | Stonebraker & Rowe 1986, postgresql.org | Process-per-connection, catalog extensibility, in-heap MVCC | None | Sec 1-3 |
| PostgreSQL | 4-6: Repo, System & Process Arch | Validated | `main.c`, `postmaster.c`, `ipci.c`, `subsystemlist.h` | `ServerLoop`, `BackendStartup`, `CreateSharedMemoryAndSemaphores` | InterDB, PG docs | `ShmemCallbacks` modular shmem init, fork-per-conn | None | Sec 4-6 |
| PostgreSQL | 7-8: Network, Auth & Protocol | Validated | `auth.c`, `postgres.c` | `ClientAuthentication`, `exec_simple_query`, `exec_parse_message` | PG protocol v3 docs | Simple vs Extended Query, `pg_hba.conf`, SCRAM-SHA-256 | None | Sec 7-8 |
| PostgreSQL | 9-12: Query Pipeline, Parser, Optimizer, Executor | Validated | `postgres.c`, `pquery.c`, `planner.c`, `execMain.c`, `execExprInterp.c`, `llvmjit_expr.c` | `pg_parse_query`, `standard_planner`, `ExecutePlan`, `ExecProcNode` | `optimizer/README`, `executor/README` | System R DP + GEQO, Volcano pull + flat `ExprEvalStep[]` + LLVM JIT | None | Sec 9-12 |
| PostgreSQL | 13-15: Storage, Layout, Indexing | Validated | `bufpage.h`, `htup_details.h`, `nbtsearch.c`, `gininsert.c`, `gist.c` | `PageHeaderData`, `HeapTupleHeaderData`, `_bt_search` | PG storage docs | 8 KiB slotted pages, 23B tuple header, B-link tree, GIN/GiST/BRIN | None | Sec 13-15 |
| PostgreSQL | 16-20: Txn, MVCC, Locking, WAL, Recovery | Validated | `heapam.c`, `heapam_visibility.c`, `vacuumlazy.c`, `xloginsert.c`, `xlog.c`, `deadlock.c` | `HeapTupleSatisfiesMVCC`, `XLogInsert`, `XLogFlush`, `StartupXLOG`, `DeadLockCheck` | PG MVCC/WAL docs | Snapshot/SSI, HOT, hint bits, FPI, ARIES redo-only recovery | None | Sec 16-20 |
| PostgreSQL | 21-24: Memory, Buffers, Parallelism, CPU | Validated | `mcxt.c`, `bufmgr.c`, `freelist.c`, `execParallel.c`, `aio/README.md` | `ReadBufferExtended`, `StrategyGetBuffer`, `ExecInitParallelPlan`, `pgaio_io_acquire` | `aio/README.md` | `MemoryContext` tree, clock-sweep, DSM/`shm_mq`, `io_uring` AIO | None | Sec 21-24 |
| PostgreSQL | 25-28: Scalability, Replication, HA, Backup | Validated | `walsender.c`, `walreceiver.c`, `logical/decode.c`, `reorderbuffer.c` | `ReorderBuffer`, `StartupXLOG` | PG replication docs | Streaming physical & logical decoding, `pg_basebackup`, Patroni external | None | Sec 25-28 |
| PostgreSQL | 29-33: OLTP/OLAP, Opts, Extensibility, Sec, Obs | Validated | `htup_details.h`, `auth.c`, `llvmjit_expr.c` | `TableAmRoutine`, `IndexAmRoutine`, `pg_stat_activity` | PG 19 release notes | OLTP strength vs OLAP row overhead, hooks, RLS, `pg_stat_*` | None | Sec 29-33 |
| PostgreSQL | 34-40: History Decisions, Trade-offs, Conclusion | Validated | All above | All above | Stonebraker 1986, PG 19 notes | Process-per-conn, in-heap MVCC bloat, 32-bit XID wraparound | None | Sec 34-40 |
| DuckDB | 1-3: History & Philosophy | Not Started | | | | | | |
| DuckDB | 4-6: Repo, System & Thread Arch | Not Started | | | | | | |
| DuckDB | 7-8: Embedded API, Client-Server & Protocol | Not Started | | | | | | |
| DuckDB | 9-12: Query Pipeline, Parser, Optimizer, Executor | Not Started | | | | | | |
| DuckDB | 13-15: Storage, Columnar Layout, Indexing | Not Started | | | | | | |
| DuckDB | 16-20: Txn, MVCC, Locking, WAL, Recovery | Not Started | | | | | | |
| DuckDB | 21-24: Memory, Buffers, Parallelism, CPU/SIMD | Not Started | | | | | | |
| DuckDB | 25-28: Scalability, Replication, HA, Backup | Not Started | | | | | | |
| DuckDB | 29-33: OLTP/OLAP, Opts, Extensibility, Sec, Obs | Not Started | | | | | | |
| DuckDB | 34-40: History Decisions, Trade-offs, Conclusion | Not Started | | | | | | |
| MySQL | 1-3: History & Philosophy | Not Started | | | | | | |
| MySQL | 4-6: Repo, System & Thread Arch | Not Started | | | | | | |
| MySQL | 7-8: Network, Auth & Protocol | Not Started | | | | | | |
| MySQL | 9-12: Query Pipeline, Parser, Optimizer, Executor | Not Started | | | | | | |
| MySQL | 13-15: Storage, InnoDB Layout, Indexing | Not Started | | | | | | |
| MySQL | 16-20: Txn, MVCC, Locking, Redo/Undo, Recovery | Not Started | | | | | | |
| MySQL | 21-24: Memory, Buffer Pool, Parallelism, CPU | Not Started | | | | | | |
| MySQL | 25-28: Scalability, Replication, HA, Backup | Not Started | | | | | | |
| MySQL | 29-33: OLTP/OLAP, Opts, Extensibility, Sec, Obs | Not Started | | | | | | |
| MySQL | 34-40: History Decisions, Trade-offs, Conclusion | Not Started | | | | | | |
| Comparative | Cross-Database Synthesis | Not Started | | | | | | |
