# Cross-Database Architectural Comparative Analysis: PostgreSQL vs. DuckDB vs. MySQL

**Inspected Commits & Versions (2026-12-14):**
- **PostgreSQL:** `postgres/postgres` @ [`1b7e95c5d76d4945cb60d1697a3a0846e52e35ce`](https://github.com/postgres/postgres/tree/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce) (`20devel`, post-PG 19)
- **DuckDB:** `duckdb/duckdb` @ [`d9a13d1b8b40f342a6661eded0831c4f7b24d62a`](https://github.com/duckdb/duckdb/tree/d9a13d1b8b40f342a6661eded0831c4f7b24d62a) (`main`, post-DuckDB 2.0.1 LTS)
- **MySQL:** `mysql/mysql-server` @ [`4573da3722ad8cb3395b032b06f990226dd2db4d`](https://github.com/mysql/mysql-server/tree/4573da3722ad8cb3395b032b06f990226dd2db4d) (`trunk`, `26.10.0.1` Innovation / post-8.4 & 9.7 LTS)

---

## 1. Architectural Philosophy & Design Assumptions (Dimensions 1–5)

Each engine optimizes for a fundamentally different point in the database design space, shaped by its founding era and target deployment:

| Dimension | PostgreSQL | DuckDB | MySQL (InnoDB) |
|---|---|---|---|
| **1. Architectural Philosophy** | Extensible, catalog-driven ORDBMS with strict ACID & pluggable access methods | In-process, zero-dependency, cache-resident analytical (OLAP) engine | Two-layer (`sql/` + `handler`) high-concurrency OLTP server |
| **2. Original Assumptions** | 1986–1996 Unix workstations; non-portable threads; small `shared_buffers` + OS page cache | 2018+ multi-core laptops/servers; large RAM; embedded in Python/R/C++ | 1995 web read-heavy servers; fast threads; pluggable storage |
| **3. Deployment Model** | Client-server daemon (`postmaster`) | Embedded in-process library (`DatabaseInstance`); 2.0 adds `Quack`/`CONNECT` | Client-server daemon (`mysqld`) |
| **4. Process & Thread Model** | **Multi-process** (`fork()` per connection) + shared memory (`ipci.c`) | **Single-process, multi-threaded** (`TaskScheduler` worker pool) | **Single-process, multi-threaded** (`THD` per connection) |
| **5. Network Protocol** | Frontend/Backend v3 (Simple + Extended Query, SCRAM-SHA-256) | Zero-copy in-process C/C++/Arrow API (optional Arrow Flight / HTTP extensions) | Classic binary/text + X Protocol (`caching_sha2_password`) |

```mermaid
flowchart LR
    subgraph PG ["PostgreSQL: Multi-Process"]
        P1["Backend Proc 1"] <--> SHM["Shared Memory (8 KiB Buffers)"]
        P2["Backend Proc 2"] <--> SHM
    end
    subgraph DDB ["DuckDB: In-Process Morsel Pool"]
        App["Host Process (Python/C++)"] --> TS["TaskScheduler Threads"]
        TS <--> BM["StandardBufferManager (256 KiB)"]
    end
    subgraph MY ["MySQL: Multi-Threaded Two-Layer"]
        T1["THD Thread 1"] --> HA["handler API"]
        T2["THD Thread 2"] --> HA
        HA <--> BP["InnoDB Buffer Pool (16 KiB)"]
    end
```

**Diagram Explanation:** Fundamental concurrency and memory-sharing topology across the three systems. PostgreSQL isolates sessions in OS processes coordinated via explicit shared memory (`ipci.c`), MySQL shares one address space across `THD` threads behind the `handler` boundary, and DuckDB embeds a parallel `TaskScheduler` directly inside the host application.

---

## 2. Query Processing, Optimization & Execution (Dimensions 6–9)

| Dimension | PostgreSQL | DuckDB | MySQL (InnoDB) |
|---|---|---|---|
| **6. Query Processing** | `pg_parse_query` -> `analyze` -> `rewrite` -> `standard_planner` -> `PortalRun` | `libpg_query` -> `Binder` -> `Optimizer` -> `PhysicalPlanGenerator` -> `PipelineExecutor` | `sql_parser` -> `sql_resolver` -> `Optimizer` -> `AccessPath` -> `ExecuteIteratorQuery` |
| **7. Parser & Binder** | Flex/Bison (`gram.y`); stateless parse, catalog-bound `analyze.c` | Embedded `libpg_query` (PG SQL dialect); `Binder` resolves `DuckCatalog` | Custom lexer + Bison (`sql_yacc.yy`); `Query_block::prepare` against `sql/dd/` |
| **8. Query Optimizer** | System R bottom-up DP (`planner.c`) + GEQO (`>=12` rels) + `EquivalenceClass` | 30+ rewrite rules + subquery unnesting + **DPHyp** hypergraph DP + HLL stats | Dual: Legacy left-deep greedy (`sql_optimizer.cc`) OR **DPHyp** Hypergraph (`join_optimizer/`) |
| **9. Execution Model** | **Pull-based Volcano** (`ExecProcNode`) + flat `ExprEvalStep[]` + LLVM JIT | **Push-based Vectorized Pipelines** (`DataChunk` of `2048` rows, `SelectionVector`) | **Pull-based Volcano** (`RowIterator::Read()` into `TABLE::record[0]`) |

```mermaid
flowchart TD
    subgraph PGExec ["PostgreSQL: Tuple-at-a-Time Pull + JIT"]
        PG_Top["ExecProcNode()"] -->|1 TupleTableSlot| PG_Join["ExecHashJoin"]
        PG_Join -->|1 TupleTableSlot| PG_Scan["ExecSeqScan (LLVM JIT Expr)"]
    end
    subgraph DDBExec ["DuckDB: Vectorized Push Pipeline"]
        DDB_Scan["TableScan (2048-row DataChunk)"] -->|push batch| DDB_Filt["Filter (SelectionVector)"]
        DDB_Filt -->|push batch| DDB_Sink["HashAggregate Sink"]
    end
    subgraph MYExec ["MySQL: RowIterator Pull"]
        MY_Top["RowIterator::Read()"] -->|1 Row| MY_Join["HashJoinIterator"]
        MY_Join -->|1 Row| MY_Scan["TableScanIterator -> ha_innobase"]
    end
```

**Diagram Explanation:** Execution engine contrast. PostgreSQL and MySQL both use pull-based Volcano iterators (amortizing expression overhead in PostgreSQL via flat `ExprEvalStep[]` and LLVM JIT), whereas DuckDB flips control flow to push-based 2,048-row `DataChunk`s to maximize CPU L1/L2 cache residency and SIMD auto-vectorization.

---

## 3. Storage, Data Layout & Indexing (Dimensions 10–12)

| Dimension | PostgreSQL | DuckDB | MySQL (InnoDB) |
|---|---|---|---|
| **10. Storage Architecture** | `TableAmRoutine` + `smgr`/`md.c` (1 GiB segments, `_fsm`, `_vm`) | `SingleFileBlockManager` (256 KiB blocks) + `RowGroupCollection` | `handlerton` + `.ibd` tablespaces (16 KiB pages, 1 MiB extents) |
| **11. Row vs. Column Orientation** | **Row-oriented** 8 KiB slotted pages; 23B `HeapTupleHeaderData`; TOAST (>2 KiB) | **Columnar** (`RowGroup` = 122,880 rows); `ColumnSegment`s compressed (ALP, FSST, Bitpack, RLE) | **Row-oriented clustered B+Tree** (16 KiB pages); 13B MVCC (`DB_TRX_ID` + `DB_ROLL_PTR`); LOB off-page |
| **12. Indexing** | Heap + secondary B-link tree (`nbtree`), GIN, GiST, SP-GiST, BRIN, Hash | **Zone Maps** (min/max per `RowGroup`/segment) + **ART** (`art.cpp`) for point lookups | **Clustered PK B+Tree**; secondary B+Trees store `(sec_key, PK)` (double lookup); FTS, R-tree |

**Architectural Trade-off:**
- **PostgreSQL's Heap + Secondary Indexes** excels when multiple indexes exist and `HOT` updates apply, because heap pages are decoupled from PK order (random PKs like UUIDv4 do not split clustered data pages). However, non-HOT updates amplify writes across *all* indexes.
- **InnoDB's Clustered PK B+Tree** gives `1`-descent PK lookups and zero heap bloat, but forces a double B+Tree lookup on non-covering secondary indexes and suffers page-split fragmentation on random PKs.
- **DuckDB's Columnar RowGroups + Zone Maps** avoids indexing overhead for analytical scans entirely, achieving massive compression ratios, while using lightweight ART indexes only where point lookups or uniqueness constraints require them.

---

## 4. Transactions, MVCC, Locking, Logging & Recovery (Dimensions 13–16)

| Dimension | PostgreSQL | DuckDB | MySQL (InnoDB) |
|---|---|---|---|
| **13. Transactions** | Lazy 32-bit `XID` (`varsup.c`); `CLOG` (`pg_xact`); 2PC (`pg_twophase`) | Timestamp `start_time`/`commit_id` (`duck_transaction_manager.cpp`) | `trx_id` (`trx0trx.cc`); internal XA/2PC between `binlog` and `redo` |
| **14. MVCC & Concurrency** | **In-heap append-only** (`xmin`/`xmax` + hint bits); `VACUUM` reclaims dead tuples; SI + **SSI** | **Optimistic HyPer-style** (`UpdateSegment` + `UndoBuffer`); write-write conflict aborts; immutable base segments | **In-place + Undo Log** (`DB_ROLL_PTR` + `ReadView`); Purge threads reclaim undo; **Next-Key (Gap) Locks** |
| **15. Logging & Durability** | Unified physical **WAL** (`xloginsert.c`) + Full-Page Writes (FPI) + Group Commit | Logical WAL (`.wal`) + copy-on-write dual-header `CheckpointManager` | InnoDB **Redo Log** (`log0write.cc`) + **Doublewrite Buffer** + Server **Binlog** (`ordered_commit` 2PC) |
| **16. Crash Recovery** | **Redo-only** (`StartupXLOG`): FPI fixes torn pages; uncommitted txns invisible in `CLOG` | `WALReplay` replays committed logical records over last dual-header checkpoint | **Redo + Undo** (`Doublewrite` fixes torn 16 KiB pages; XID reconciliation with `binlog`) |

```mermaid
flowchart LR
    subgraph PGMVCC ["PostgreSQL: In-Heap MVCC"]
        PG_V1["Old Tuple (xmin=100, xmax=101)"] --> PG_V2["New Tuple (xmin=101, xmax=0)"]
        PG_V2 -.-> PG_Vac["VACUUM reclaims Old Tuple"]
    end
    subgraph DDBMVCC ["DuckDB: Optimistic Delta MVCC"]
        DDB_Base["Compressed ColumnSegment (Immutable)"] --> DDB_Delta["UpdateSegment / UndoBuffer"]
        DDB_Delta -.-> DDB_CP["Checkpoint compacts"]
    end
    subgraph MYMVCC ["MySQL InnoDB: In-Place + Undo"]
        MY_Row["Clustered Row (In-Place Update, trx_id=101)"] --> MY_Undo["Undo Log (Before-Image trx_id=100)"]
        MY_Undo -.-> MY_Purge["Purge Thread truncates"]
    end
```

**Diagram Explanation:** The three MVCC storage strategies side by side. PostgreSQL appends new versions into heap pages (`VACUUM` cleanup), InnoDB overwrites in place and pushes before-images to Undo Logs (`Purge` cleanup), and DuckDB isolates deltas in `UpdateSegment`s to keep compressed columnar blocks immutable.

---

## 5. Memory, Buffers, Parallelism & Hardware Optimization (Dimensions 17–21)

| Dimension | PostgreSQL | DuckDB | MySQL (InnoDB) |
|---|---|---|---|
| **17. Memory Management** | Hierarchical `MemoryContext` (`aset`, `generation`, `slab`, `bump`) + `work_mem` spill | `ArenaAllocator` + `TemporaryMemoryManager` (`memory_limit` + `.tmp` spill) | `MEM_ROOT` arena + per-thread `sort_buffer`/`join_buffer` + `TempTable` spill |
| **18. Buffer Management** | `shared_buffers` (8 KiB, Clock-Sweep + ring buffers) + OS Page Cache or Direct I/O | `StandardBufferManager` (256 KiB blocks, eviction queue) + `ExternalFileCache` | InnoDB Buffer Pool (16 KiB, scan-resistant midpoint LRU `5/8` new / `3/8` old) |
| **19. Parallelism** | Intra-query multi-process (`ExecInitParallelPlan`, DSM + `shm_mq`, `Gather`) | **Morsel-driven** work stealing (`TaskScheduler`, `PipelineTask`s, no mid-pipeline locks) | Thread-per-connection; **single-threaded `SELECT`** in Community (parallel DDL/`COUNT(*)`) |
| **20. CPU Utilization** | Flat `ExprEvalStep[]` + **LLVM JIT** (`llvmjit_expr.c`) + `HeapTupleSatisfiesMVCCBatch` | **SIMD auto-vectorization** over 2048-row vectors + zero-copy `SelectionVector` | Instruction-heavy row-at-a-time `RowIterator`s; lock-free Redo buffer reservation |
| **21. Hardware Optimization** | **`io_uring` AIO & Direct I/O** (`src/backend/storage/aio/`), hardware CRC32C | L1/L2 cache-sized vectors, ALP/FSST compressed execution, async S3 I/O | `O_DIRECT` default (8.4+), `innodb_io_capacity=10000`, AHI/Change Buffer off by default |

---

## 6. Scalability, Replication, HA, Extensibility, Security & Observability (Dimensions 22–27)

| Dimension | PostgreSQL | DuckDB | MySQL (InnoDB) |
|---|---|---|---|
| **22. Scalability** | Vertical (64–128 cores, `io_uring`); Horizontal via Read Replicas & external Citus | Vertical (all cores + out-of-core spill); Horizontal via Parquet/DuckLake/MotherDuck | Vertical (high OLTP concurrency); Horizontal via Read Replicas, Group Repl, Vitess |
| **23. Replication** | Native **Physical WAL** streaming (`walsender`) + **Logical Decoding** (`pgoutput`) | None native (lakehouse/Parquet export; 2.0 `Quack` local multi-process) | Native **Logical Binlog** (`ROW` + GTID) + **Group Replication** (Paxos) |
| **24. High Availability** | External orchestrators (Patroni + etcd/Consul); `pg_rewind` | Host-managed / single-node; dual-header atomic checkpoints | Native **Group Replication** + MySQL Shell/Router (InnoDB Cluster) |
| **25. Extensibility** | **Deepest:** Custom types, operators, `IndexAmRoutine`, `TableAmRoutine`, FDWs, hooks | Signed C++ extensions (`httpfs`, `parquet`, `iceberg`, `vss`, `postgres_scanner`) | `handlerton` storage engines, auth/audit plugins, components |
| **26. Security** | `pg_hba.conf`, SCRAM-SHA-256, TLS, RBAC, native **Row-Level Security (RLS)** | Host OS permissions + `enable_external_access=false` + `SecretManager` | `caching_sha2_password`, TLS, dynamic privileges, tablespace encryption (no RLS) |
| **27. Observability** | `EXPLAIN (ANALYZE, BUFFERS, WAL)`, `pg_stat_activity` WaitEvents, `pg_stat_statements` | `EXPLAIN ANALYZE`, `QueryProfiler` (JSON/tree), `duckdb_memory()` | `performance_schema`, `EXPLAIN FORMAT=TREE/ANALYZE`, `SHOW ENGINE INNODB STATUS` |

---

## 7. Workloads, Evolution, Legacy Constraints & Future Directions (Dimensions 28–35)

| Dimension | PostgreSQL | DuckDB | MySQL (InnoDB) |
|---|---|---|---|
| **28. OLTP Performance** | Strongest for complex OLTP, rich constraints, SSI, and HOT updates | Unsuited for high-concurrency OLTP (optimistic conflict aborts, RowGroup churn) | Strongest for high-throughput point-PK OLTP with short transactions |
| **29. OLAP Performance** | Moderate-to-good (Parallel Query + LLVM JIT), limited by 23B row headers | **Dominant** (10x–100x faster via columnar storage, compression, SIMD vectors) | Weakest natively in Community (single-threaded `RowIterator`); requires HeatWave |
| **30. Operational Complexity** | Moderate-high (`VACUUM`/bloat tuning, external PgBouncer + Patroni for scale) | **Minimal** (zero-config embedded library, single file) | Moderate (Buffer Pool/HLL monitoring, Binlog/GTID replication topology) |
| **31. Architectural Evolution** | 1986 no-overwrite -> MVCC (99) -> WAL (01) -> Parallel (16) -> AIO/`io_uring` (25–26) | 2019 pull-Volcano -> 2021 push-pipelines -> 2024 1.0 -> 2026 2.0 `Quack`/`CONNECT` | 1995 MyISAM -> 2001 InnoDB -> 2005 2PC -> 2018 8.0 DD/Iterators -> 2023+ Hypergraph |
| **32. Legacy Constraints** | Process-per-connection; 32-bit `XID` wraparound; in-heap MVCC bloat | Single-node embedded roots (multi-process `Quack` is brand new in 2.0) | `handler` boundary tax; dual-log (`binlog` + `redo`) 2PC; single-threaded `SELECT` |
| **33. Modernization Challenges** | Multi-threading debate (`postmaster` -> threads); eliminating double buffering via Direct I/O | Bridging embedded single-node speed with multi-process/lakehouse concurrency | Making Hypergraph Optimizer default; adding intra-query parallelism to Community |
| **34. Engineering Trade-offs** | Extensibility + `O(1)` abort vs. `VACUUM` & connection memory | Analytical throughput + zero-ops vs. OLTP concurrency & HA | Predictable PK OLTP + no `VACUUM` vs. secondary index lookups & dual-log 2PC |
| **35. Future Directions** | Full `io_uring` Direct I/O adoption, pluggable Table AMs, multi-threaded PG | DuckLake lakehouse native workflows, `Quack` maturity, async cloud I/O | Hypergraph Optimizer GA default, continued InnoDB NVMe optimization |

---

## 8. Synthesis: Choosing the Right Architecture for the Workload

There is no universal "best" database architecture—every engine's strength is the direct consequence of its structural trade-offs:

1. **Choose PostgreSQL** when you need **general-purpose transactional correctness + rich SQL + extensibility**: complex relational schemas, Row-Level Security, JSONB/GIN/GiST/PostGIS/`pgvector` indexing, Serializable Snapshot Isolation (SSI), and mixed OLTP + moderate analytical queries.
2. **Choose DuckDB** when you need **single-node analytical speed + zero operational footprint**: interactive data science, embedded BI, ETL pipelines over Parquet/CSV/S3/Iceberg, or larger-than-RAM aggregations directly inside Python/R/C++/Node.js applications.
3. **Choose MySQL (InnoDB)** when you need **high-throughput, predictable point-PK OLTP**: web-scale transactional services with monotonic primary keys, high connection concurrency (without needing an external pooler for moderate thread counts), and native Paxos-based HA (Group Replication / InnoDB Cluster).
