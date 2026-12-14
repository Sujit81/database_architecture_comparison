# MySQL Architecture Deep Dive

**Inspected Repository:** `https://github.com/mysql/mysql-server`  
**Inspected Commit:** [`4573da3722ad8cb3395b032b06f990226dd2db4d`](https://github.com/mysql/mysql-server/tree/4573da3722ad8cb3395b032b06f990226dd2db4d) (`trunk`, `26.10.0.1` Innovation)  
**Latest Releases (as of 2026-12-14):** MySQL 9.7 LTS (April 2026), MySQL 8.4 LTS, and MySQL 26.10.0.1 Innovation (October 2026)  
**Investigation Date:** 2026-12-14

---

## 1. Executive Summary

MySQL is a single-process, multi-threaded relational database management system defined by a **two-layer pluggable architecture**: a **Server Layer** (connection handling, SQL parsing, optimization, iterator execution, and binary logging) decoupled via the `handler`/`handlerton` interface (`sql/handler.h`) from **Pluggable Storage Engines**, chiefly **InnoDB** (`storage/innobase/`).

Unlike PostgreSQL's multi-process in-heap MVCC model or DuckDB's embedded columnar vectorized engine, MySQL assigns one OS thread (`THD`) per client connection inside a single `mysqld` process, executes queries via a Volcano-style `RowIterator` tree (`sql/iterators/`), and delegates physical storage, locking, and crash recovery to InnoDB. InnoDB stores every table as a **clustered B+Tree** ordered by Primary Key on 16 KiB pages, implements **undo-log-based MVCC** (in-place updates with `DB_ROLL_PTR` rollback chains), prevents phantom reads in `REPEATABLE READ` via **Next-Key (Gap + Record) Locking**, and coordinates durability with the Server Layer's replication Binary Log via an **internal Two-Phase Commit (`MYSQL_BIN_LOG::ordered_commit`)**.

---

## 2. Database History and Evolution

```mermaid
timeline
    title MySQL Architectural Evolution
    1995 : MySQL 1.0 (TcX / Monty) : Lightweight SQL wrapper over ISAM/MyISAM, thread-per-connection
    2001 : MySQL 3.23 + InnoDB : Pluggable storage engine API; ACID transactions & row locks via InnoDB
    2005 : MySQL 5.0 : Internal XA/2PC between Binlog and InnoDB redo log
    2010 : MySQL 5.5 : InnoDB becomes default storage engine (replacing MyISAM)
    2016 : MySQL 5.7 : Group Replication (Paxos) & InnoDB Cluster
    2018-2023 : MySQL 8.0 : Transactional Data Dictionary, Iterator Executor, Hypergraph Optimizer (8.0.23+), Dynamic Redo Log (8.0.30)
    2024-2026 : MySQL 8.4 LTS / 9.7 LTS / 26.10 IR : O_DIRECT default, Change Buffer/AHI off by default, Calendar Versioning
```

**Diagram Explanation:** MySQL's evolution from a fast non-transactional ISAM wrapper (1995) to an ACID transactional engine via InnoDB (2001–2010), Group Replication HA (2016), and modern optimizer/storage overhauls (8.0–26.10).

- **1995–2000 (TcX / MySQL AB):** Created by Michael "Monty" Widenius and David Axmark for fast web read workloads over ISAM/MyISAM (table-level locks, no transactions).
- **2001–2010 (InnoDB Integration):** Heikki Tuuri's InnoDB engine plugged into MySQL's `handler` API, bringing clustered B+Trees, undo-based MVCC, and crash recovery. In MySQL 5.0 (2005), internal 2PC synchronized InnoDB's redo log with MySQL's replication `binlog`.
- **2018–2026 (MySQL 8.0 -> 8.4 LTS -> 9.7 LTS / 26.10 IR):** Eliminated `.frm` metadata files in favor of an InnoDB-backed Transactional Data Dictionary, replaced the legacy `JOIN`/`QEP_TAB` executor with a clean `RowIterator` engine (`CreateIteratorFromAccessPath`), added a `DPHyp`-based Hypergraph Optimizer (`sql/join_optimizer/`), and tuned InnoDB defaults for NVMe SSDs (`innodb_flush_method=O_DIRECT`, `innodb_io_capacity=10000`, `innodb_change_buffering=none`, `innodb_adaptive_hash_index=OFF`).

---

## 3. Original Architectural Philosophy

1. **Thread-per-Connection Simplicity:** A single `mysqld` process spawns lightweight OS threads (`THD`), sharing memory directly (Buffer Pool, Table Cache) without SysV/POSIX shared-memory IPC overhead.
2. **Pluggable Storage Engine Separation (`sql/handler.h`):** Separating SQL parsing/optimization from physical storage allowed MySQL to support MyISAM, InnoDB, Memory, NDB Cluster, and RocksDB (MyRocks) behind one SQL interface.
3. **Clustered Index & In-Place Update MVCC (InnoDB):** Inspired by Oracle, InnoDB updates clustered B+Tree records in place and pushes old row versions to Undo Logs, keeping primary-key lookups fast and avoiding table bloat—at the cost of secondary index double-lookups and undo-chain traversal on long-running reads.

---

## 4. Repository Structure and Navigation

MySQL is built with CMake (`CMakeLists.txt`), with the Server Layer in [`sql/`](https://github.com/mysql/mysql-server/tree/4573da3722ad8cb3395b032b06f990226dd2db4d/sql) and InnoDB in [`storage/innobase/`](https://github.com/mysql/mysql-server/tree/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase).

```mermaid
flowchart TD
    Main["sql/mysqld.cc (mysqld_main)"] --> Conn["sql/conn_handler/ & sql/auth/"]
    Conn --> Parse["sql/sql_parse.cc (do_command, dispatch_command)"]
    Parse --> Opt["sql/sql_optimizer.cc & sql/join_optimizer/"]
    Opt --> Exec["sql/sql_union.cc (ExecuteIteratorQuery) & sql/iterators/"]
    Exec --> Handler["sql/handler.h (handler / handlerton API)"]
    Exec --> Binlog["sql/binlog.cc (MYSQL_BIN_LOG::ordered_commit)"]
    Handler --> InnoDB["storage/innobase/handler/ha_innodb.cc"]
    InnoDB --> Btr["btr/ (Clustered B+Tree)"]
    InnoDB --> Buf["buf/ (Buffer Pool & Doublewrite)"]
    InnoDB --> Trx["trx/ & read/ (Undo, Purge, ReadView)"]
    InnoDB --> Lock["lock/ (Record, Gap, Next-Key Locks)"]
    InnoDB --> Log["log/ (Redo Log Ring)"]
```

**Diagram Explanation:** Subsystem dependency map showing the Server Layer (`sql/`) crossing the `handler`/`handlerton` boundary into InnoDB (`storage/innobase/`).

| Subsystem | Directory | Key Files / Symbols |
|---|---|---|
| Server Entry | `sql/` | [`mysqld.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/mysqld.cc) (`mysqld_main`) |
| Command & Parser | `sql/` | [`sql_parse.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/sql_parse.cc) (`do_command`, `dispatch_command`), `sql_yacc.yy` |
| Optimizers | `sql/`, `sql/join_optimizer/` | `sql_optimizer.cc`, [`join_optimizer.h`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/join_optimizer/join_optimizer.h), `hypergraph.cc` |
| Iterator Executor | `sql/`, `sql/iterators/` | [`sql_union.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/sql_union.cc) (`CreateIteratorFromAccessPath`, `ExecuteIteratorQuery`) |
| Engine Boundary | `sql/` | [`handler.h`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/handler.h) (`handlerton`, `handler`) |
| Binary Log & 2PC | `sql/` | [`binlog.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/binlog.cc) (`MYSQL_BIN_LOG::ordered_commit`) |
| InnoDB Handler | `storage/innobase/handler/` | [`ha_innodb.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/handler/ha_innodb.cc) (`ha_innobase`) |
| InnoDB B+Tree | `storage/innobase/btr/` | [`btr0cur.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/btr/btr0cur.cc) (`btr_cur_search_to_nth_level`) |
| InnoDB Buffer Pool | `storage/innobase/buf/` | [`buf0buf.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/buf/buf0buf.cc) (`buf_page_get_gen`), `buf0dblwr.cc` |
| InnoDB Txn & MVCC | `storage/innobase/trx/`, `read/` | [`trx0trx.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/trx/trx0trx.cc) (`trx_commit_low`), [`read0types.h`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/include/read0types.h) (`ReadView`) |
| InnoDB Locks | `storage/innobase/lock/` | [`lock0lock.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/lock/lock0lock.cc) (`lock_rec_lock`) |
| InnoDB Redo Log | `storage/innobase/log/` | [`log0write.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/log/log0write.cc) (`log_write_up_to`) |

---

## 5. Overall System Architecture

```mermaid
flowchart TB
    Client["Client (Connector / CLI / Router)"] -->|MySQL Protocol / X Protocol| Listener["mysqld Connection Acceptor"]
    Listener --> THD1["Worker Thread 1 (THD)"]
    Listener --> THD2["Worker Thread 2 (THD)"]
    subgraph ServerLayer ["MySQL Server Layer (sql/)"]
        Parser["Parser & Resolver"]
        Opt["Optimizer & RowIterator Executor"]
        DD["Transactional Data Dictionary"]
        Binlog["Binary Log (binlog.cc)"]
    end
    THD1 --> ServerLayer
    THD2 --> ServerLayer
    ServerLayer -->|"handler / handlerton API"| InnoDB
    subgraph InnoDB ["InnoDB Storage Engine (storage/innobase/)"]
        BP["Buffer Pool (16 KiB pages) & Doublewrite"]
        Undo["Undo Logs & Purge Threads"]
        Redo["Redo Log Buffer & 32-file Ring"]
        Disk[".ibd Tablespaces"]
    end
```

**Diagram Explanation:** Single-process `mysqld` architecture separating the Server Layer (threads, SQL compilation, binlog) from InnoDB (Buffer Pool, Undo/Redo, `.ibd` files).

---

## 6. Process and Thread Architecture

- **Single OS Process (`mysqld`):** `mysqld_main()` (`sql/mysqld.cc:9206`) initializes `my_init()`, loads system variables, initializes the InnoDB engine (`innobase_init`), runs crash recovery if needed, and starts network acceptors.
- **Thread-per-Connection:** Each client connection gets a dedicated OS thread (`THD` object) from `Connection_handler_manager` (cached in `thread_cache_size` to avoid `pthread_create` overhead). Enterprise Edition offers a Thread Pool plugin (`M:N` multiplexing).
- **InnoDB Background Threads:** Page cleaner threads (flushing dirty pages), I/O handler threads (read/write), log writer/flusher threads, purge threads (reclaiming undo logs), and lock timeout/deadlock threads.

---

## 7. Client-Server and Network Architecture

- **MySQL Classic Wire Protocol (`sql/net_serv.cc`):** Packet-framed TCP/Unix socket protocol with a 4-byte header (3-byte payload length + 1-byte sequence ID). Supports `COM_QUERY` (text protocol) and `COM_STMT_PREPARE`/`COM_STMT_EXECUTE` (binary prepared statement protocol).
- **X Protocol (`plugin/x/`):** Protobuf-based asynchronous/pipelined protocol on port 33060 supporting CRUD document store and SQL.
- **Multiplexing & Routing:** Core Community MySQL has no built-in connection multiplexer; **MySQL Router** or **ProxySQL** handles pooling and read/write splitting externally.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as mysqld (THD)
    S->>C: Initial Handshake Packet (Server Version, Salt, Capabilities)
    C->>S: Handshake Response (User, Auth Plugin, Auth Data, TLS Request)
    S->>C: AuthSwitch / caching_sha2_password Exchange -> OK Packet
    C->>S: COM_QUERY ("SELECT * FROM t WHERE id=1")
    S->>C: Column Count + Column Definition* + Row* + EOF/OK Packet
```

**Diagram Explanation:** Server-first MySQL handshake protocol followed by `COM_QUERY` result streaming.

---

## 8. Connection and Authentication Lifecycle

```mermaid
flowchart LR
    Accept["TCP Accept (VIO Socket)"] --> Cache{"Thread Cache Hit?"}
    Cache -->|Yes| Reuse["Assign Cached Worker Thread"]
    Cache -->|No| Spawn["Spawn New OS Thread (THD)"]
    Reuse --> Auth["acl_authenticate() (caching_sha2_password / SSL)"]
    Spawn --> Auth
    Auth --> Loop["do_command(THD) Loop"]
```

**Diagram Explanation:** Connection lifecycle in `mysqld`. `caching_sha2_password` is the default authentication plugin in MySQL 8.4+/9.x (`mysql_native_password` disabled/removed).

---

## 9. SQL Query Processing Pipeline

```mermaid
flowchart LR
    SQL["SQL Packet (COM_QUERY)"] --> LexParse["thd->sql_parser() (sql_lex.cc + sql_yacc.yy)"]
    LexParse -->|LEX / Query_block| Resolve["Item & Table Resolution (sql_resolver.cc)"]
    Resolve -->|Resolved AST| Opt["Optimizer -> AccessPath Tree"]
    Opt --> Iter["CreateIteratorFromAccessPath() -> RowIterator"]
    Iter --> Exec["ExecuteIteratorQuery() -> Read() Loop"]
    Exec --> Net["Protocol_classic::send_result_set_row()"]
```

**Diagram Explanation:** Complete query pipeline from `do_command()` (`sql/sql_parse.cc:1347`) through `CreateIteratorFromAccessPath()` (`sql/sql_union.cc:669`) and `ExecuteIteratorQuery()` (`sql/sql_union.cc:1068`).

**Verified Call Chain:**
`do_command()` -> `dispatch_command()` -> `mysql_parse()` -> `thd->sql_parser()` -> `mysql_execute_command()` -> `Sql_cmd_dml::execute()` -> `Query_expression::optimize()` -> `CreateIteratorFromAccessPath()` -> `Query_expression::ExecuteIteratorQuery()` -> `RowIterator::Read()` -> `ha_innobase::index_read()` / `rnd_next()`.

---

## 10. Query Parser and Semantic Analysis

- **Lexer & Parser (`sql/sql_lex.cc`, `sql/sql_yacc.yy`):** Hand-written lexer paired with a Bison LALR(1) grammar producing `LEX` and `Query_block` structures.
- **Resolver (`sql/sql_resolver.cc`):** `Query_block::prepare()` binds table/column references against the **Transactional Data Dictionary** (`sql/dd/`), expands views, checks privileges (`ACL`), and transforms subqueries (semi-join / materialization).

---

## 11. Query Optimizer

MySQL 8.x/9.x/26.x maintains **two optimizers** that both emit `AccessPath` trees:

```mermaid
flowchart TD
    QB["Resolved Query_block"] --> Switch{"hypergraph_optimizer=on?"}
    Switch -->|No: Traditional| Trad["JOIN::optimize() -> Greedy Left-Deep Search (QEP_TAB)"]
    Switch -->|Yes: Hypergraph| Hyp["FindBestQueryPlan() -> JoinHypergraph + DPhyp"]
    Trad --> AP["Convert to AccessPath Tree"]
    Hyp --> AP
    AP --> Iter["CreateIteratorFromAccessPath()"]
```

**Diagram Explanation:** Dual optimizer architecture (`sql/sql_optimizer.cc` vs. `sql/join_optimizer/join_optimizer.cc`).

1. **Traditional Optimizer (`sql/sql_optimizer.cc`, `sql/sql_planner.cc`):** Uses greedy/depth-bounded search (`optimizer_search_depth`) over **left-deep join trees** (`QEP_TAB`), favoring Nested Loop Joins and Block Nested Loop / Hash Joins.
2. **Hypergraph Optimizer (`sql/join_optimizer/`):** Introduced in 8.0.23+ (opt-in in Community, enabled in HeatWave), models joins as a `JoinHypergraph` (`make_join_hypergraph.cc`), uses **DPhyp** (`subgraph_enumeration.h`) to explore **bushy join trees**, and defaults to Hash Joins with `AccessPath` costing (`cost_model.cc`).
3. **Histograms & Statistics:** InnoDB persistent index statistics (`innodb_stats_persistent`) plus `ANALYZE TABLE ... UPDATE HISTOGRAM` (auto-updated in 8.4 LTS) feed selectivity estimation (`estimate_selectivity.cc`).

---

## 12. Query Execution Engine

```mermaid
flowchart TD
    Root["ExecuteIteratorQuery(THD)"] --> TopIter["Top RowIterator::Read()"]
    TopIter -->|"pull into TABLE::record[0]"| HJ["HashJoinIterator / NestedLoopIterator"]
    HJ -->|"Read()"| Scan["IndexRangeScanIterator / TableScanIterator"]
    Scan -->|"ha_rnd_next / ha_index_read_map"| Handler["ha_innobase::..."]
    Handler --> Btr["btr_cur_search_to_nth_level()"]
```

**Diagram Explanation:** MySQL 8.0.20+ Volcano-style `RowIterator` execution engine (`sql/iterators/`, `sql/sql_union.cc:1068`).

- **Unified Iterator Model:** Replaced the legacy `JOIN::exec()` / `QEP_TAB` special-case loops. Every operator (`TableScanIterator`, `FilterIterator`, `HashJoinIterator`, `AggregateIterator`, `SortingIterator`) implements `Init()` and `Read()`, pulling one row at a time into `TABLE::record[0]` row buffers.

---

## 13. Storage Architecture

- **Pluggable Storage Engine Boundary (`sql/handler.h`):** The Server Layer has zero knowledge of `.ibd` files or B+Tree pages; it communicates exclusively through `handlerton` (engine-level) and `handler` (table-cursor-level) virtual methods.
- **InnoDB Tablespaces (`storage/innobase/fil/`, `fsp/`):** Each table defaults to its own `.ibd` file (`innodb_file_per_table = ON`), organized into **Extents** (64 contiguous 16 KiB pages = 1 MiB) and **Segments** (leaf/non-leaf B+Tree segments).

```mermaid
flowchart TB
    Server["MySQL Server (handler API)"] --> HA["ha_innobase (ha_innodb.cc)"]
    HA --> BTree["Clustered & Secondary B+Trees (btr0cur.cc)"]
    BTree --> BP["InnoDB Buffer Pool (buf0buf.cc, 16 KiB)"]
    BP -->|Flush| DBLWR["Doublewrite Buffer (buf0dblwr.cc)"]
    DBLWR -->|O_DIRECT| IBD[".ibd Tablespace Files"]
```

**Diagram Explanation:** InnoDB storage stack from `ha_innobase` through B+Trees, Buffer Pool, Doublewrite Buffer, and `.ibd` files.

---

## 14. Data Layout and Physical Storage

```mermaid
flowchart LR
    Page["16 KiB InnoDB Page (FIL_PAGE_LSN, Page Header)"] --> Inf["Infimum & Supremum Records"]
    Inf --> Recs["Compact Row Records (Linked List by PK)"]
    Recs --> Hdr["Row Header + DB_TRX_ID (6B) + DB_ROLL_PTR (7B) + Columns"]
    Page --> Dir["Page Directory (Slots for Binary Search)"]
```

**Diagram Explanation:** InnoDB 16 KiB B+Tree leaf page layout (`UNIV_PAGE_SIZE_DEF` in `include/univ.i`).

- **Clustered Index Organization:** Every InnoDB table **must** have a clustered index (the `PRIMARY KEY`, or the first `UNIQUE NOT NULL` index, or a hidden 6-byte `DB_ROW_ID`). Leaf pages store the full row payload inline, ordered by PK.
- **Row Overhead:** Every row carries `DB_TRX_ID` (6 bytes, last modifying transaction) and `DB_ROLL_PTR` (7 bytes, pointer to Undo Log record). Oversized `BLOB`/`TEXT`/`JSON` columns spill to off-page `lob/` pages.

---

## 15. Indexing and Access Methods

```mermaid
flowchart TD
    Query["SELECT * FROM t WHERE name = 'Alice'"] --> Sec["Secondary B+Tree (name -> PK)"]
    Sec -->|"Covering Index?"| Cov["Return (name, PK) directly"]
    Sec -->|"Need other cols"| Clust["Clustered B+Tree Lookup (PK -> Full Row)"]
```

**Diagram Explanation:** Secondary index double-lookup in InnoDB (`btr_cur_search_to_nth_level` in `btr0cur.cc:618`).

- **Clustered vs. Secondary B+Trees:** Because secondary index leaf records store `(secondary_key, primary_key)` instead of physical page/slot offsets, page splits in the clustered index **never** require updating secondary indexes—but non-covering secondary index scans must perform a second B+Tree descent on the PK!
- **Full-Text (`fts/`) & Spatial R-Trees (`gis/`):** InnoDB natively implements inverted FTS indexes and R-tree spatial indexes.

---

## 16. Transaction Management

```mermaid
stateDiagram-v2
    [*] --> Active: trx_start_low() (Read-only until first write)
    Active --> Prepared: trx_prepare() (Binlog 2PC Phase 1)
    Active --> Committed: trx_commit_low() (Single-engine)
    Prepared --> Committed: trx_commit_low() (After Binlog Sync)
    Active --> RolledBack: trx_rollback_to_savepoint() (Apply Undo Log)
```

**Diagram Explanation:** InnoDB transaction lifecycle (`trx0trx.cc:2191`) including `Prepared` state for Binlog 2PC.

---

## 17. MVCC and Concurrency Control

```mermaid
sequenceDiagram
    participant T1 as Txn 1 (trx_id=101)
    participant Page as Clustered B+Tree Row (trx_id=100)
    participant Undo as Undo Log Segment
    participant T2 as Txn 2 (ReadView: up=101, m_ids=[101])
    T1->>Undo: Write before-image of row to Undo Log
    T1->>Page: Update row IN PLACE (DB_TRX_ID=101, DB_ROLL_PTR->Undo)
    T2->>Page: SELECT -> sees DB_TRX_ID=101 in ReadView active/future
    T2->>Undo: Follow DB_ROLL_PTR to reconstruct trx_id=100 version!
    T1->>T1: COMMIT
    T2->>Page: SELECT again (Repeatable Read uses same ReadView) -> Still reconstructs trx_id=100!
```

**Diagram Explanation:** Undo-based MVCC in InnoDB (`ReadView` in `include/read0types.h:49`, `trx0undo.cc`).

- **Contrast with PostgreSQL:** InnoDB updates rows **in place** and pushes old versions to the **Undo Log**. Readers (`ReadView`) reconstruct older versions on the fly via `DB_ROLL_PTR`. Rollback is `O(changes)` (applying undo records), whereas PostgreSQL rollback is `O(1)`—but InnoDB avoids heap table bloat and index write amplification on non-indexed updates.
- **Purge Threads (`trx0purge.cc`):** Background purge threads truncate undo logs once no active `ReadView` can see them. Long-running transactions prevent purging, causing **History List Length (HLL)** growth.

---

## 18. Locking and Deadlock Management

- **Next-Key Locking (`storage/innobase/lock/lock0lock.cc:1849`):** Under MySQL's default `REPEATABLE READ` isolation, locking reads (`SELECT ... FOR UPDATE`, `UPDATE`, `DELETE`) acquire **Next-Key Locks** (`LOCK_ORDINARY` = Record Lock + Gap Lock on the interval before the record) to prevent phantom inserts—unlike PostgreSQL's SI/SSI which does not use gap locks.
- **Deadlock Detection:** InnoDB maintains an in-memory lock hash table and runs wait-for graph cycle detection (`lock_deadlock_check`), immediately rolling back the smaller transaction upon detecting a deadlock (can be disabled via `innodb_deadlock_detect=OFF` in ultra-high-concurrency workloads, relying on `innodb_lock_wait_timeout`).

---

## 19. Write Path and Durability

```mermaid
flowchart LR
    DML["UPDATE / INSERT"] --> Undo["Write Undo Log (protected by Redo)"]
    Undo --> Page["Modify Page in Buffer Pool (in-place)"]
    Page --> RedoBuf["Write Redo Record to Log Buffer (mtr_commit)"]
    RedoBuf --> Prep["2PC Phase 1: InnoDB Prepare (log_write_up_to fsync)"]
    Prep --> Binlog["2PC Phase 2a: Binlog Group Commit (Flush -> Sync -> Commit)"]
    Binlog --> Commit["2PC Phase 2b: InnoDB Commit (Clear Undo / Mark Committed)"]
```

**Diagram Explanation:** Write path and internal Two-Phase Commit (`MYSQL_BIN_LOG::ordered_commit` at `sql/binlog.cc:7530`, `log_write_up_to` at `log0write.cc:1058`).

- **Doublewrite Buffer:** Before dirty 16 KiB pages are flushed from the Buffer Pool to `.ibd` files, they are written sequentially to the Doublewrite Buffer (`buf0dblwr.cc`) so a 4 KiB partial/torn page write on crash can be repaired before redo replay.

---

## 20. Logging and Crash Recovery

```mermaid
flowchart TD
    Crash["Crash / Unclean Restart"] --> ScanRedo["Scan InnoDB Redo Log from Last Checkpoint LSN"]
    ScanRedo --> DBLWR{"Torn 16 KiB Page?"}
    DBLWR -->|Yes| FixPage["Restore Clean Page from Doublewrite Buffer"]
    DBLWR -->|No| ApplyRedo["Apply Physiological Redo Records (idempotent via FIL_PAGE_LSN)"]
    FixPage --> ApplyRedo
    ApplyRedo --> BinlogCheck["Reconcile Prepared Txns against Binary Log (XID match)"]
    BinlogCheck -->|XID in Binlog| CommitPrep["Commit Prepared Txn"]
    BinlogCheck -->|XID NOT in Binlog| RollbackPrep["Rollback via Undo Log"]
```

**Diagram Explanation:** ARIES-style physiological redo + undo recovery reconciled with the Server Layer Binary Log via XID matching.

---

## 21. Memory Management

```mermaid
flowchart TD
    Global["Global InnoDB Memory (mysqld process)"] --> BP["Buffer Pool (innodb_buffer_pool_size, 50-80% RAM)"]
    Global --> LogBuf["Redo Log Buffer (innodb_log_buffer_size)"]
    Global --> AHI["Adaptive Hash Index (Optional)"]
    Session["Per-Thread (THD) Memory"] --> MEMROOT["MEM_ROOT Arena (Query/Txn Scoped)"]
    Session --> Buffers["sort_buffer, join_buffer, read_buffer, tmp_table"]
```

**Diagram Explanation:** Shared global memory (Buffer Pool) vs. per-thread `MEM_ROOT` arena and execution buffers in `mysqld`.

- **MEM_ROOT (`include/my_alloc.h`):** Arena allocator used by the Server Layer for ASTs, `AccessPath`s, and `Item`s—freed in bulk at statement/connection end.
- **Spill-to-Disk:** `TempTable` engine (`storage/temptable/`) spills in-memory derived/group-by tables to InnoDB on-disk temporary tables when `temptable_max_ram` is exceeded.

---

## 22. Buffer and Cache Architecture

```mermaid
flowchart LR
    Req["buf_page_get_gen(page_id)"] --> Hash["Page Hash Lookup in Buffer Pool Instance"]
    Hash -->|Hit| Young{"In Old Sublist (3/8)?"}
    Young -->|Yes & > old_blocks_time| Move["Move to Head of New Sublist (5/8)"]
    Young -->|No| Return["Return buf_block_t*"]
    Hash -->|Miss| Free["Allocate from Free/LRU Tail + Read .ibd (O_DIRECT)"]
```

**Diagram Explanation:** InnoDB's scan-resistant midpoint-insertion LRU (`buf0buf.cc:4473`) partitioned across `innodb_buffer_pool_instances`.

---

## 23. Parallelism and Scheduling

```mermaid
flowchart TB
    Conn["Client Connections (Thread-per-Connection)"] -->|"1:1 OS Thread"| Exec["Sequential Single-Threaded Query Execution (RowIterator)"]
    DDL["InnoDB Parallel Index Build / Check Table"] -->|"innodb_ddl_threads"| Workers["InnoDB Parallel Read/Sort Threads"]
    Repl["Replica Applier"] -->|"replica_parallel_workers"| Appliers["Dependency-Tracked Parallel Appliers"]
```

**Diagram Explanation:** Concurrency vs. intra-query parallelism in Community MySQL.

- **Intra-Query Parallelism Gap:** Unlike PostgreSQL (Parallel Gather workers) and DuckDB (morsel-driven pipeline parallelism), **Community MySQL executes standard `SELECT` queries single-threaded per connection** (InnoDB parallelizes `COUNT(*)` / `CHECK TABLE` / `CREATE INDEX` DDL via `innodb_parallel_read_threads` and `innodb_ddl_threads`, while MySQL HeatWave's RAPID engine adds distributed/parallel OLAP).

---

## 24. CPU and Hardware Optimizations

- **Lock-Free Redo Log Buffer (MySQL 8.0+):** Replaced the monolithic `log_sys->mutex` with sharded concurrent writes into the redo log buffer (`log0write.cc`), using dedicated log writer/flusher threads and atomic LSN reservation.
- **NVMe / SSD Defaults (8.4 LTS+):** `innodb_flush_method = O_DIRECT`, `innodb_io_capacity = 10000`, `innodb_adaptive_hash_index = OFF` (avoiding AHI latch contention on many-core CPUs), and `innodb_change_buffering = none`.
- **Hardware CRC32C:** Accelerated page/redo checksums via SSE4.2 / ARMv8 CRC instructions.

---

## 25. Scalability

- **Vertical Scalability:** Scales to high OLTP concurrency on 64–128+ core machines thanks to partitioned Buffer Pool instances, lock-free redo log reservations, and `O_DIRECT` I/O. Bounded on single-query analytical scale by single-threaded `RowIterator` execution.
- **Horizontal Scalability:**
  - **Native:** Asynchronous/Semi-synchronous Read Replicas (Binary Log + GTIDs), **Group Replication** (Paxos-based multi-writer/single-primary consensus plugin in `plugin/group_replication/`), and **MySQL NDB Cluster** (separate shared-nothing engine).
  - **External Ecosystem:** Horizontal sharding is not native to InnoDB; external proxies/orchestrators like **Vitess** or **ProxySQL** provide sharding.

---

## 26. Replication & 27. High Availability

```mermaid
flowchart LR
    Primary["Primary: ordered_commit() -> Binlog (GTID)"] --> Dump["Binlog Dump Thread"]
    Dump -->|Async / Semi-Sync| IO["Replica I/O Thread -> Relay Log"]
    IO --> Coord["Replica Coordinator -> Parallel SQL Workers"]
    Primary <-->|"Paxos / GCS"| GR["Group Replication Peers (plugin/group_replication/)"]
```

**Diagram Explanation:** Asynchronous/semi-synchronous Binlog replication vs. Paxos-based Group Replication (InnoDB Cluster).

- **Logical Binary Log (`sql/binlog.cc`):** Defaults to `ROW` format (`binlog_format=ROW`), logging row-level before/after images with **GTIDs** (`Global Transaction Identifiers`) for crash-safe replica failover.
- **Group Replication (`plugin/group_replication/`):** Native Paxos-based consensus group with certification-based conflict detection; **MySQL Shell + MySQL Router** orchestrate InnoDB Cluster HA.

---

## 28. Backup and Restore

```mermaid
flowchart LR
    Live["Live mysqld / InnoDB"] -->|"mysqldump / mysqlpump"| Logical["Logical SQL / CSV Export"]
    Live -->|"Clone Plugin (storage/innobase/clone/)"| Phys["Physical Snapshot + Redo LSN Sync"]
    Live -->|"Percona XtraBackup (external)"| Hot["Hot Physical Page Copy + Redo Apply"]
```

**Diagram Explanation:** MySQL backup mechanisms, including InnoDB's native **Clone Plugin** (`storage/innobase/clone/`) for physical snapshots.

---

## 29. OLTP and OLAP Workload Characteristics

- **OLTP Strengths:** Clustered PK lookups (`1` B+Tree descent), in-place updates (no heap bloat), fast point queries via thread-per-connection, and mature Group Commit + Binlog replication.
- **OLAP Limitations:** Single-threaded `RowIterator` query execution (in Community MySQL), 16 KiB row-oriented pages, and secondary index double-lookups limit analytical scan/aggregation throughput compared to DuckDB or PostgreSQL Parallel Query.

---

## 30. Advanced Optimizations

| Layer | Bottleneck | Optimization | Implementation | Trade-offs |
|---|---|---|---|---|
| **Durability/Sync** | Redo + Binlog dual `fsync()` per txn | **Binlog Group Commit** (`ordered_commit` Flush/Sync/Commit) | [`sql/binlog.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/binlog.cc) | Slight commit latency batching |
| **Redo Log** | `log_sys->mutex` contention on many cores | Lock-free concurrent log buffer + 32-file dynamic ring | [`log0write.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/log/log0write.cc) | Added complexity in log writer threads |
| **Buffer Pool** | Full-table scans evicting hot OLTP pages | Midpoint-insertion LRU (3/8 old sublist) | [`buf0buf.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/buf/buf0buf.cc) | Requires tuning `innodb_old_blocks_pct` |
| **Optimizer** | Left-deep greedy planner failing on complex joins | **Hypergraph Optimizer** (`DPhyp` + bushy trees + Hash Join) | [`sql/join_optimizer/`](https://github.com/mysql/mysql-server/tree/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/join_optimizer) | Still opt-in in Community Edition |

---

## 31. Extensibility and Plugin Architecture

- **Component & Plugin API (`components/`, `sql/handler.h`):** Storage engines (`handlerton`), authentication plugins, audit plugins, full-text parsers, Group Replication, and X Protocol. Unlike PostgreSQL, MySQL does **not** emphasize user-defined SQL types/operators/index AMs inside the query planner.

---

## 32. Security Architecture

- **Authentication & TLS:** `caching_sha2_password` (SHA-256 challenge-response) + mandatory TLS options (`require_secure_transport`).
- **Authorization:** Fine-grained privilege tables (`mysql.user`, `db`, `tables_priv`) and dynamic privileges (`ROLE`s), **without** native Row-Level Security (RLS) policies (unlike PostgreSQL).
- **Data-at-Rest Encryption:** Native InnoDB tablespace & redo/undo encryption (`keyring` component).

---

## 33. Observability and Performance Diagnostics

- **`performance_schema` (`storage/perfschema/`):** Low-overhead in-memory instrumentation of waits, mutexes, stages, statements, memory allocations, and replication status.
- **`EXPLAIN FORMAT=TREE` / `EXPLAIN ANALYZE`:** Prints actual `RowIterator` timing, row counts, and loops (`explain_access_path.cc`).
- **`SHOW ENGINE INNODB STATUS`:** Real-time dump of Buffer Pool, History List Length (HLL), lock waits, and semaphores.

---

## 34–37. Historical Architectural Decisions, Problems, Responses, and Trade-offs

| Dimension | Decision 1: Server Layer vs. Storage Engine Split | Decision 2: Clustered PK B+Tree + Undo MVCC | Decision 3: Statement/Row Binlog Separate from Redo |
|---|---|---|---|
| **Original Decision** | Separate `sql/` from `handler` storage engines (1995–2001). | Every InnoDB table clustered by PK; in-place updates + Undo Log. | Server Layer owns `binlog` for replication; InnoDB owns `redo`. |
| **Emerging Limitation** | Dual metadata (`.frm` vs InnoDB dict), single-threaded executor, complex 2PC. | Secondary index double-lookups; random PKs (UUIDv4) fragment B+Trees; HLL bloat on long txns. | **2PC (`ordered_commit`) overhead** and dual `fsync()` between binlog and redo log. |
| **Engineering Response** | 8.0 Transactional Data Dictionary, `RowIterator` + `AccessPath`, Hypergraph Optimizer. | `innodb_buffer_pool` midpoint LRU, parallel DDL, `UUID_TO_BIN` swap. | Binlog Group Commit (`ordered_commit`) amortizing `fsync()` across concurrent commits. |
| **Remaining Trade-off** | Community MySQL `SELECT` remains single-threaded; `handler` boundary limits storage-pushdown. | Random PKs still hurt write throughput; long txns still bloat Undo tablespaces. | Two separate transaction logs remain in core MySQL (unlike PostgreSQL's unified WAL). |

---

## 38. Lessons for Database Architects

1. **Decoupling Server and Storage has a long-term tax:** While `handler` enabled MyISAM->InnoDB migration, it forced two metadata catalogs (until 8.0), two transaction logs (`binlog` + `redo`), and an extra virtual-call boundary per row.
2. **Clustered indexes + Undo MVCC vs. Heap + In-Heap MVCC:** In-place clustered updates eliminate table bloat and `VACUUM`, making InnoDB predictable for high-update OLTP—provided primary keys are monotonic and transactions stay short.

---

## 39. Complete End-to-End System Orchestration

```mermaid
sequenceDiagram
    participant Client
    participant THD as mysqld Worker (THD)
    participant Opt as Optimizer / RowIterator
    participant HA as ha_innobase
    participant BP as Buffer Pool / Redo / Undo
    participant Binlog as Binary Log (2PC)
    Client->>THD: COM_QUERY ("UPDATE t SET v=1 WHERE id=5")
    THD->>Opt: Parse -> Resolve -> AccessPath -> RowIterator
    Opt->>HA: ha_innobase::index_read_map(PK=5)
    HA->>BP: buf_page_get_gen() + lock_rec_lock(LOCK_X)
    HA->>BP: Write Undo before-image + Update row in-place + Redo
    THD->>Binlog: ordered_commit(): InnoDB Prepare -> Binlog Sync -> InnoDB Commit
    Binlog-->>THD: Durable
    THD-->>Client: OK Packet
```

**Diagram Explanation:** Complete end-to-end orchestration of an `UPDATE` statement across the Server Layer (`THD`, `RowIterator`, `binlog.cc`) and InnoDB (`ha_innobase`, `buf0buf.cc`, `lock0lock.cc`, `log0write.cc`).

---

## 40. Conclusion: The Complete Architectural Picture

### A. Architectural Identity
MySQL is a **two-layer, thread-per-connection OLTP relational database** defined by the contract between its SQL Server Layer (`sql/`) and its default transactional engine, InnoDB (`storage/innobase/`). Its architectural identity rests on three pillars: (1) a single multi-threaded `mysqld` process sharing a unified InnoDB Buffer Pool, (2) clustered Primary Key B+Trees with in-place updates and Undo-Log MVCC, and (3) a logical Binary Log (`binlog`) synchronized with InnoDB's physical Redo Log via internal Two-Phase Commit (`ordered_commit`).

### B. System Orchestration
`mysqld_main()` (`sql/mysqld.cc`) boots the server, initializes the InnoDB engine and Transactional Data Dictionary, and listens for connections. Each client session is bound to a worker thread (`THD`) that runs `do_command()` -> `dispatch_command()` (`sql/sql_parse.cc`). Queries are parsed (`sql_yacc.yy`), resolved (`sql_resolver.cc`), optimized by either the traditional left-deep optimizer or the `DPHyp`-based Hypergraph Optimizer (`sql/join_optimizer/`) into an `AccessPath` tree, and executed by pulling rows through `RowIterator::Read()` (`sql/sql_union.cc`). At the `handler` boundary (`sql/handler.h`), `ha_innobase` descends clustered/secondary B+Trees (`btr0cur.cc`) over 16 KiB Buffer Pool pages (`buf0buf.cc`), enforces Next-Key Locks (`lock0lock.cc`), records Undo/Redo entries, and commits durably via `MYSQL_BIN_LOG::ordered_commit()` (`sql/binlog.cc`).

### C. Internal Component Relationships
- **Server vs. Engine Boundary:** `handler`/`handlerton` cleanly isolates SQL syntax, ACLs, and `binlog` from InnoDB's pages, latches, and B+Trees, though it requires internal XA/2PC to keep both layers crash-consistent.
- **Buffer Pool, Redo & Doublewrite:** InnoDB's Buffer Pool (`buf0buf.cc`) caches 16 KiB pages; the Redo Log (`log0write.cc`) guarantees durability on commit; and the Doublewrite Buffer (`buf0dblwr.cc`) protects against 4 KiB partial page writes during dirty page flushing.
- **MVCC & Locking:** `ReadView` (`read0types.h`) provides non-blocking consistent reads via `DB_ROLL_PTR` undo chains, while `lock_rec_lock()` (`lock0lock.cc`) provides Next-Key locking for phantom-free `REPEATABLE READ`.

### D. Architectural Strengths
1. **High-Concurrency OLTP Efficiency:** Thread-per-connection shares the Buffer Pool directly without IPC; clustered PK lookups require a single B+Tree descent; and in-place updates avoid heap bloat and `VACUUM` overhead.
2. **Group Commit & Crash-Safe Replication:** `ordered_commit` batches `fsync()` across concurrent transactions, while GTID-based `ROW` binary logging enables reliable read replicas and Paxos-based Group Replication.
3. **Modernized 8.0–9.x/26.x Core:** The `RowIterator` executor, `AccessPath` abstraction, Transactional Data Dictionary, and `DPHyp` Hypergraph Optimizer have replaced MySQL's legacy 1990s internals.

### E. Architectural Weaknesses
1. **Single-Threaded Query Execution:** Community MySQL still executes `SELECT` queries on a single thread per connection, limiting single-query OLAP performance.
2. **Secondary Index & Random PK Penalties:** Every non-covering secondary index lookup requires a second B+Tree descent on the Primary Key, and random PKs (e.g., UUIDv4) cause B+Tree page splits and Buffer Pool fragmentation.
3. **Dual-Log 2PC & Long-Transaction Undo Bloat:** Maintaining both `redo` and `binlog` requires 2PC coordination, and long-running `ReadView`s stall Undo Purge threads, inflating History List Length (HLL).

### F. Historical Consequences
Monty Widenius's 1995 pluggable storage engine design enabled MySQL to adopt InnoDB in 2001 and survive the transition to ACID workloads—but it also locked MySQL into a two-layer split (`binlog` in `sql/` vs. `redo` in `innobase/`) that required decades of engineering (internal 2PC in 5.0, Group Commit in 5.6, Transactional Data Dictionary in 8.0) to make seamless.

### G. Performance Characteristics
MySQL/InnoDB excels at high-throughput OLTP with monotonic primary keys, point lookups, short transactions, and read-heavy web workloads. It struggles on complex multi-terabyte analytical aggregations (without HeatWave) and workloads with massive secondary-index churn on random PKs.

### H. Scalability Characteristics
Vertically, InnoDB scales to 100+ cores for OLTP via sharded redo buffers, partitioned Buffer Pool instances, and `O_DIRECT` I/O. Horizontally, native scaling supports Read Replicas and Group Replication (InnoDB Cluster), while sharding requires external middleware (Vitess, ProxySQL).

### I. Hardware Implications
InnoDB's 16 KiB pages require the Doublewrite Buffer on 4 KiB-sector SSDs; modern NVMe arrays prompted MySQL 8.4+ to default `innodb_flush_method=O_DIRECT`, `innodb_io_capacity=10000`, and disable Change Buffering and Adaptive Hash Index to eliminate CPU latch bottlenecks.

### J. Engineering Lessons
- **Unified logging vs. Two-Phase Commit:** Keeping replication logs and storage WAL in one engine (like PostgreSQL) avoids internal 2PC complexity, whereas separating them demands careful Group Commit engineering.
- **In-place vs. Append-only MVCC:** Clustered B+Tree in-place updates trade `VACUUM` bloat for undo-chain reconstruction and secondary index double-lookups.

### K. Final Mental Model
Think of MySQL as a **two-story factory**: on the upper floor (`sql/`), worker threads (`THD`) parse SQL, plan `AccessPath`s, pull rows through `RowIterator`s, and journal logical changes to the `binlog`; on the lower floor (`storage/innobase/`), InnoDB manages 16 KiB clustered B+Tree pages in a giant shared Buffer Pool, writing old versions to Undo Logs and physical deltas to a 32-file Redo Log ring—with an elevator (`ordered_commit` 2PC) ensuring both floors always agree on what committed.

---

## Source-Code Reference Table

| Subsystem | File | Key Symbols | Link |
|---|---|---|---|
| Server Entry | `sql/mysqld.cc` | `mysqld_main` | [`mysqld.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/mysqld.cc) |
| Command Loop | `sql/sql_parse.cc` | `do_command`, `dispatch_command`, `mysql_execute_command` | [`sql_parse.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/sql_parse.cc) |
| Engine API | `sql/handler.h` | `handlerton`, `handler` | [`handler.h`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/handler.h) |
| Hypergraph Opt | `sql/join_optimizer/join_optimizer.h` | `FindBestQueryPlan` | [`join_optimizer.h`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/join_optimizer/join_optimizer.h) |
| Iterator Exec | `sql/sql_union.cc` | `CreateIteratorFromAccessPath`, `ExecuteIteratorQuery` | [`sql_union.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/sql_union.cc) |
| Binlog & 2PC | `sql/binlog.cc` | `MYSQL_BIN_LOG::ordered_commit` | [`binlog.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/sql/binlog.cc) |
| InnoDB Handler | `storage/innobase/handler/ha_innodb.cc` | `ha_innobase` | [`ha_innodb.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/handler/ha_innodb.cc) |
| B+Tree Search | `storage/innobase/btr/btr0cur.cc` | `btr_cur_search_to_nth_level` | [`btr0cur.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/btr/btr0cur.cc) |
| Buffer Pool | `storage/innobase/buf/buf0buf.cc` | `buf_page_get_gen` | [`buf0buf.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/buf/buf0buf.cc) |
| ReadView | `storage/innobase/include/read0types.h` | `ReadView` | [`read0types.h`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/include/read0types.h) |
| Row/Gap Locks | `storage/innobase/lock/lock0lock.cc` | `lock_rec_lock` | [`lock0lock.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/lock/lock0lock.cc) |
| Redo Log | `storage/innobase/log/log0write.cc` | `log_write_up_to` | [`log0write.cc`](https://github.com/mysql/mysql-server/blob/4573da3722ad8cb3395b032b06f990226dd2db4d/storage/innobase/log/log0write.cc) |
