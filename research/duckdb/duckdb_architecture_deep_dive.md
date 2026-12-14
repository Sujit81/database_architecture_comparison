# DuckDB Architecture Deep Dive

**Inspected Repository:** `https://github.com/duckdb/duckdb`  
**Inspected Commit:** [`d9a13d1b8b40f342a6661eded0831c4f7b24d62a`](https://github.com/duckdb/duckdb/tree/d9a13d1b8b40f342a6661eded0831c4f7b24d62a) (`main`, post-DuckDB 2.0.1 LTS)  
**Latest Stable Release (as of 2026-12-14):** DuckDB 2.0.1 LTS (released November 20, 2026)  
**Investigation Date:** 2026-12-14

---

## 1. Executive Summary

DuckDB is an in-process, columnar, vectorized analytical relational database management system (OLAP) engineered to bring high-throughput analytical SQL execution directly inside host applications (Python, R, C++, Java, Node.js, Rust) with zero external runtime dependencies. Created at CWI Amsterdam in 2018–2019 by Mark Raasveldt and Hannes Mühleisen, DuckDB fuses three foundational academic architectures into a single portable C++ library: **MonetDB/X100-style vectorized execution** (`DataChunk`s of 2,048 values), **HyPer-style push-based morsel-driven parallelism**, and **DataBlocks-inspired compressed columnar storage** (`RowGroup`s of 122,880 rows with Zone Maps).

Unlike PostgreSQL and MySQL, DuckDB does not default to a multi-process or multi-threaded network server; instead, `DatabaseInstance` lives inside the host process's address space, sharing memory directly with DataFrame libraries (Arrow, Pandas, Polars) via zero-copy buffers. With DuckDB 2.0 ("Cinnamon Teal"), the engine has expanded beyond strict single-process embedding to support multi-process concurrent writes (`Quack`), remote catalog `CONNECT` execution (`ClientContext::SubmitStatement`), native `VARIANT` semi-structured types, triggers, and asynchronous cloud object-store I/O.

---

## 2. Database History and Evolution

```mermaid
timeline
    title DuckDB Architectural Evolution
    2018 : MonetDBLite lessons : Need for purpose-built embedded OLAP engine
    2019 : SIGMOD 2019 Paper : DuckDB announced (libpg_query, vectorized, MVCC)
    2021 : Push-Based Execution : Replaced pull-based Volcano with Pipeline/Morsel model
    2022-2023 : Lightweight Compression & Out-of-Core : ALP, FSST, Bitpacking, Disk Spilling
    2024 : DuckDB 1.0.0 ("SnowDuck") : Stable backward-compatible storage format
    2025 : DuckDB 1.4 LTS : Redesigned parallel Sort, DuckLake lakehouse format
    2026 : DuckDB 2.0 LTS ("Cinnamon Teal") : Quack multi-process writes, VARIANT, Triggers, Async S3
```

**Diagram Explanation:** DuckDB's rapid evolution from its 2019 SIGMOD debut through the 2021 push-based pipeline rewrite, 2022–2023 compression/spilling milestones, 1.0 storage stability (2024), and 2.0 LTS capabilities (2026).

- **Pre-history (MonetDBLite, 2015–2018):** Raasveldt and Mühleisen built MonetDBLite by embedding MonetDB into R/Python, but discovered that adapting a client-server engine (with global signal handlers, `exit()` calls, and socket assumptions) created fragility. DuckDB was built from scratch in C++11/C++17 with strict embeddability rules ([SIGMOD 2019](https://duckdb.org/pdf/SIGMOD2019-demo-duckdb.pdf)).
- **2021 (Push-Based Pipeline Rewrite):** Switched from pull-based vectorized Volcano to push-based pipelines (`PipelineExecutor`) with explicit `Source -> Operator -> Sink` boundaries, unlocking lock-free morsel-driven parallelism.
- **2024–2026 (1.0 Stability to 2.0 LTS):** Stabilized on-disk storage in 1.0.0 (June 2024) and introduced `Quack` multi-process write coordination, `VARIANT` columns, triggers, and `CONNECT` remote execution in 2.0.0 LTS (October 2026).

---

## 3. Original Architectural Philosophy

1. **Zero-Dependency Embeddability:** No `exit()`, no global signal handlers, no modification of process-wide locale or working directory, and no mandatory external shared libraries (MIT-licensed, amalgamated build option).
2. **SQLite-like Simplicity, OLAP-First Speed:** Single-file database storage (`SingleFileBlockManager`), instant startup, and zero configuration knobs—automatically adapting thread counts and memory limits to the host.
3. **Cache-Resident Vectorized Execution:** Rather than tuple-at-a-time interpretation (high instruction-cache miss rate) or full-column materialization (MonetDB's memory bandwidth bottleneck), DuckDB processes vectors of `STANDARD_VECTOR_SIZE = 2048` values sized to fit in CPU L1/L2 cache.
4. **Optimistic ACID MVCC without Sacrificing Scans:** Supports concurrent transactions and updates via HyPer-style `UndoBuffer`s and `RowVersionManager`s while keeping immutable columnar `ColumnSegment`s compressed for analytical scans.

---

## 4. Repository Structure and Navigation

DuckDB's core engine resides in [`src/`](https://github.com/duckdb/duckdb/tree/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src) and headers in [`src/include/duckdb/`](https://github.com/duckdb/duckdb/tree/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/include/duckdb), built with CMake (`CMakeLists.txt`).

```mermaid
flowchart TD
    Main["main/ (DuckDB, ClientContext)"] --> Parser["parser/ (libpg_query -> SQLStatement)"]
    Parser --> Planner["planner/ (Binder -> LogicalOperator)"]
    Planner --> Optimizer["optimizer/ (Rules + DPHyp JoinOrder)"]
    Optimizer --> PhysPlan["execution/physical_plan_generator.cpp"]
    PhysPlan --> Parallel["parallel/ (Executor, Pipeline, TaskScheduler)"]
    Parallel --> ExecOps["execution/operator/ (HashJoin, Agg, Scan)"]
    ExecOps --> Storage["storage/ (DataTable, RowGroup, BufferManager)"]
    ExecOps --> Txn["transaction/ (DuckTransactionManager, UndoBuffer)"]
    Storage --> Compression["storage/compression/ (ALP, FSST, Bitpack)"]
    Storage --> ART["execution/index/art/ (ART Index)"]
```

**Diagram Explanation:** Top-down subsystem dependency map from `DatabaseInstance` / `ClientContext` (`src/main/`) through SQL compilation (`parser/`, `planner/`, `optimizer/`), parallel pipeline scheduling (`parallel/`), physical operators (`execution/`), and columnar storage/MVCC (`storage/`, `transaction/`).

| Subsystem | Directory | Key Files / Symbols |
|---|---|---|
| Entry & Context | `src/main/` | [`database.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/main/database.cpp) (`DuckDB`, `DatabaseInstance`), [`client_context.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/main/client_context.cpp) (`RunStatementInternal`, `SubmitStatement`) |
| Parser & Binder | `src/parser/`, `src/planner/` | `ParseStatementsInternal` (`libpg_query`), `Binder` |
| Optimizer | `src/optimizer/` | [`optimizer.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/optimizer/optimizer.cpp) (`RunBuiltInOptimizers`), [`dphyp_enumerator.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/optimizer/join_order/dphyp_enumerator.cpp) (`DPHypEnumerator`) |
| Physical Plan & Ops | `src/execution/` | `PhysicalPlanGenerator`, `PhysicalOperator`, `expression_executor.cpp` |
| Parallel & Pipelines | `src/parallel/` | [`executor.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/parallel/executor.cpp), [`pipeline_executor.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/parallel/pipeline_executor.cpp), [`task_scheduler.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/parallel/task_scheduler.cpp) |
| Storage & Compression | `src/storage/` | `row_group.cpp`, `standard_buffer_manager.cpp`, `single_file_block_manager.cpp`, `write_ahead_log.cpp` |
| Transactions | `src/transaction/` | [`duck_transaction_manager.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/transaction/duck_transaction_manager.cpp), `undo_buffer.cpp` |
| Indexing | `src/execution/index/art/` | `art.cpp`, `node48.cpp`, `node256.cpp` |

---

## 5. Overall System Architecture

```mermaid
flowchart TB
    Host["Host Process (Python / R / C++ / CLI)"] -->|"C/C++ API"| CC["ClientContext (Connection)"]
    CC --> DB["DatabaseInstance (Shared State)"]
    subgraph DB ["DatabaseInstance"]
        Cat["CatalogManager & DuckCatalog"]
        TM["DuckTransactionManager"]
        BM["StandardBufferManager"]
        TS["TaskScheduler (Worker Thread Pool)"]
        EM["ExtensionManager (Parquet, HTTPFS, Arrow)"]
    end
    BM <--> File["Single-File Storage (.duckdb) & WAL (.wal)"]
    EM <--> External["Parquet / CSV / S3 / Iceberg / Arrow"]
```

**Diagram Explanation:** In-process architecture of DuckDB. Multiple `ClientContext` connections share a single `DatabaseInstance` containing the catalog, transaction manager, buffer pool, and `TaskScheduler` worker thread pool.

---

## 6. Process and Thread Architecture

- **Single-Process, Multi-Threaded:** DuckDB runs inside the host application's OS process. `DatabaseInstance::Initialize()` initializes a global `TaskScheduler` (`src/parallel/task_scheduler.cpp`) with a pool of worker threads (`threads` setting, defaulting to CPU core count).
- **Thread Contexts:** Each worker thread maintains a `ThreadContext` (`thread_context.cpp`) for lock-free profiling and local state, pulling `Task` objects in `TaskScheduler::ExecuteForever()` (`task_scheduler.cpp:203`).
- **Thread Safety:** Each `Connection` / `ClientContext` serializes its own active query via `ClientContextLock`, while multiple `Connection`s execute concurrently against the shared `DatabaseInstance`.

---

## 7. Embedded API, Client-Server, and Network Architecture

- **In-Process Boundary:** DuckDB eliminates TCP serialization overhead by passing pointers to `DataChunk`s and Arrow C Data Interface (`ArrowArray`/`ArrowSchema`) directly in memory via `src/main/capi/` and language bindings.
- **DuckDB 2.0 `CONNECT` & `Quack`:** `ClientContext::SubmitStatement()` (`client_context.cpp:752`) includes an `is_connected` chokepoint that routes SQL to a remote catalog via `RemoteExecute()` and wraps the result as a local `TableRef`. DuckDB 2.0 also introduced `Quack` for multi-process concurrent writes to a single database file, and external extensions (Arrow Flight SQL, `httpserver`, MotherDuck) provide remote wire protocols.

```mermaid
sequenceDiagram
    participant App as Host App (Python/C++)
    participant CC as ClientContext
    participant Ex as Executor & TaskScheduler
    App->>CC: Connection::Query(sql)
    CC->>CC: Acquire ClientContextLock
    CC->>Ex: Parse -> Bind -> Optimize -> PhysicalPlan
    Ex->>Ex: Parallel Pipeline Execution (DataChunks)
    Ex-->>CC: Materialized / Streamed QueryResult
    CC-->>App: Zero-copy Arrow / DataChunk fetch
```

**Diagram Explanation:** In-process API boundary showing zero-network-serialization `QueryResult` delivery.

---

## 8. Connection and Authentication Lifecycle

```mermaid
flowchart LR
    Open["DuckDB(path, DBConfig)"] --> Cache{"DBInstanceCache Hit?"}
    Cache -->|Yes| Reuse["Share Existing DatabaseInstance"]
    Cache -->|No| Init["InitializeInstance() -> Load Catalog & WAL Replay"]
    Reuse --> Conn["Connection(db) -> Create ClientContext"]
    Init --> Conn
    Conn --> Secret["SecretManager (S3/HTTP Tokens)"]
```

**Diagram Explanation:** Embedded lifecycle via `DBInstanceCache` (`db_instance_cache.cpp`). Traditional user/password HBA authentication is absent in embedded mode (OS file permissions govern `.duckdb` files), while `SecretManager` (`src/main/secret/`) manages cloud credentials (S3, GCS, Azure).

---

## 9. SQL Query Processing Pipeline

```mermaid
flowchart LR
    SQL["SQL String"] --> Parse["libpg_query -> SQLStatement"]
    Parse --> Bind["Binder -> Bound LogicalOperator Tree"]
    Bind --> Opt["Optimizer::RunBuiltInOptimizers()"]
    Opt --> Phys["PhysicalPlanGenerator -> PhysicalOperator Tree"]
    Phys --> Pipe["Executor::Initialize() -> MetaPipelines & Pipelines"]
    Pipe --> Run["PipelineExecutor::Execute() (2048-row DataChunks)"]
    Run --> Res["QueryResult (Stream or Materialized)"]
```

**Diagram Explanation:** End-to-end SQL compilation and execution pipeline in `ClientContext::RunStatementInternal()` (`src/main/client_context.cpp:735`).

**Verified Call Chain:**
`ClientContext::RunStatementInternal()` -> `ParseStatementsInternal()` -> `CreatePreparedStatement()` (`Binder::Bind()` -> `Optimizer::Optimize()` -> `PhysicalPlanGenerator::CreatePlan()`) -> `ExecutePreparedStatement()` -> `Executor::Initialize()` -> `TaskScheduler` -> `PipelineExecutor::Execute()`.

---

## 10. Query Parser and Semantic Analysis

- **Parser (`third_party/libpg_query`):** DuckDB embeds PostgreSQL's battle-tested Bison/Flex SQL parser (`libpg_query`) to guarantee broad PostgreSQL SQL dialect compatibility, transforming the PostgreSQL parse tree into DuckDB `SQLStatement` AST nodes (`src/parser/`).
- **Binder (`src/planner/binder/`):** Resolves table/column references against `DuckCatalog`, performs type inference and implicit casting, expands `*` / `COLUMNS(...)` expressions, and outputs a bound `LogicalOperator` tree.

---

## 11. Query Optimizer

```mermaid
flowchart TD
    Log["Bound LogicalOperator Tree"] --> Rewrite["Expression Rewriter (Constant Folding, Simplification)"]
    Rewrite --> Filter["Filter & Projection Pushdown + Unused Column Pruning"]
    Filter --> Unnest["Subquery Unnesting (Correlated -> Join/MarkJoin)"]
    Unnest --> JoinOrder["JoinOrderOptimizer (DPHypEnumerator + HLL Cardinality)"]
    JoinOrder --> StatProp["Statistics Propagation (Zone Map Pruning)"]
    StatProp --> TopN["TopN / Limit Pushdown"]
```

**Diagram Explanation:** Optimizer pass pipeline in `Optimizer::RunBuiltInOptimizers()` (`src/optimizer/optimizer.cpp:149`).

- **Rule-Based & Algebraic Passes (`src/optimizer/rule/`):** 30+ rewrite rules perform constant folding, boolean distributivity, regex/LIKE prefix optimization, and `IN`-clause simplification.
- **Unnesting (`unnest_rewriter`):** Systematically decorrelates correlated subqueries (Neumann & Kemper algorithm) into hash/mark joins so they execute in vectorized pipelines rather than nested loops.
- **Cost-Based Join Ordering (`src/optimizer/join_order/dphyp_enumerator.cpp`):** Uses **DPHyp** (Dynamic Programming over Hypergraphs) to find optimal join orders even for complex non-inner/hypergraph join predicates, guided by HyperLogLog distinct-count estimates.

---

## 12. Query Execution Engine

```mermaid
flowchart TD
    Source["Source: TableScan (Morsel of RowGroup)"] -->|"push DataChunk (2048 rows)"| Op1["Operator: PhysicalFilter (SelectionVector)"]
    Op1 -->|"push DataChunk"| Op2["Operator: PhysicalProjection (ExpressionExecutor)"]
    Op2 -->|"push DataChunk"| Sink["Sink: PhysicalHashAggregate / HashJoin Build"]
    Sink -->|"Combine() & Finalize()"| NextPipe["Next Pipeline Source"]
```

**Diagram Explanation:** Push-based vectorized pipeline (`src/parallel/pipeline_executor.cpp`) separating non-blocking `Operator`s from pipeline-breaking `Sink`s.

- **Vectorized DataChunks (`VectorType`):** Every operator processes `DataChunk`s of up to `STANDARD_VECTOR_SIZE = 2048` rows. Columns are `Vector`s that can be `FLAT_VECTOR`, `CONSTANT_VECTOR` (1 value broadcast to 2048), `DICTIONARY_VECTOR` (zero-copy `SelectionVector` indirection after filters!), `SEQUENCE_VECTOR`, or `FSST_VECTOR` (operating directly on compressed strings).
- **Push-Based Pipelines:** Unlike PostgreSQL's pull-based `ExecProcNode()`, DuckDB's `PipelineExecutor::ExecutePushInternal()` pushes chunks forward from `Source` through `Operator`s into a `Sink`, improving CPU instruction/data cache locality and eliminating virtual call overhead per row.

---

## 13. Storage Architecture

```mermaid
flowchart TB
    DT["DataTable"] --> RGC["RowGroupCollection"]
    RGC --> RG1["RowGroup 0 (122,880 rows)"]
    RGC --> RG2["RowGroup 1 (122,880 rows)"]
    RG1 --> C1["ColumnData (col A) -> ColumnSegments"]
    RG1 --> C2["ColumnData (col B) -> ColumnSegments"]
    RG1 --> RVM["RowVersionManager (Delete/Insert Bitmaps)"]
    C1 --> ZM["Zone Maps (min/max/has_null)"]
    C1 --> Comp["Compression (ALP / FSST / Bitpack / RLE)"]
```

**Diagram Explanation:** DuckDB's PAX/columnar storage hierarchy (`src/storage/table/row_group_collection.cpp`, `row_group.cpp`, `column_data.cpp`).

- **Single-File Block Manager (`single_file_block_manager.cpp`):** Stores all tables, metadata, and ART indexes in one `.duckdb` file divided into 256 KiB blocks (default `BLOCK_ALLOC_SIZE`), using copy-on-write dual database headers for atomic checkpoints.
- **Buffer Manager (`standard_buffer_manager.cpp`):** Manages both persistent blocks and temporary spill files (`temporary_file_manager.cpp`) under a unified `memory_limit`.

---

## 14. Data Layout and Physical Storage

```mermaid
flowchart LR
    RG["RowGroup (122,880 rows = 60 x 2048)"] --> SegA["Col A Segment (Bitpacked 256 KiB Block)"]
    RG --> SegB["Col B Segment (FSST Compressed Strings)"]
    RG --> SegC["Col C Segment (ALP Floats)"]
    RG --> Val["Validity Segment (Roaring Bitmap)"]
```

**Diagram Explanation:** Columnar physical layout per `RowGroup` (`DEFAULT_ROW_GROUP_SIZE = 122880ULL` in `storage_info.hpp:23`).

- **Compression (`src/storage/compression/`):** Automatically selects per-segment compression during `CHECKPOINT`: `Bitpacking`, `RLE`, `Dictionary`, `FSST` / `DictFSST` (string symbol-table compression enabling filter evaluation without full decompression), `ALP` / `ALPRD` (lossless floating-point), `Chimp`/`Patas`, `Roaring` (validity masks), and `ZSTD`.

---

## 15. Indexing and Access Methods

```mermaid
flowchart TD
    Query["Scan with Predicate (WHERE id = 42 or x > 100)"] --> Choice{"Selective Point Lookup?"}
    Choice -->|Range / Bulk Scan| ZM["Zone Map Pruning (min/max per RowGroup & ColumnSegment)"]
    Choice -->|Point Lookup / PK| ART["ART Index Lookup (Node4 -> Node16 -> Node48 -> Node256)"]
    ART -->|RowID| Fetch["Fetch RowGroup Column Values"]
    ZM -->|Surviving RowGroups| Scan["Vectorized Columnar Scan"]
```

**Diagram Explanation:** Dual access path: Zone Maps (`table_statistics.cpp`) prune entire 122,880-row `RowGroup`s and segments for analytical scans, while **Adaptive Radix Trees (ART)** (`src/execution/index/art/`) accelerate point lookups and enforce `PRIMARY KEY`/`UNIQUE` constraints.

---

## 16. Transaction Management

```mermaid
stateDiagram-v2
    [*] --> Active: StartTransaction (start_time = global_ts)
    Active --> LocalStorage: INSERT / UPDATE / DELETE (UndoBuffer + LocalStorage)
    LocalStorage --> Validate: CommitTransaction()
    Validate --> Committed: No Write-Write Conflict -> Assign commit_id + Flush WAL
    Validate --> Aborted: Conflict Detected -> Rollback UndoBuffer
    Active --> Aborted: ROLLBACK -> UndoBuffer::Rollback()
```

**Diagram Explanation:** Optimistic MVCC transaction lifecycle (`src/transaction/duck_transaction_manager.cpp`).

---

## 17. MVCC and Concurrency Control

```mermaid
sequenceDiagram
    participant T1 as Txn 1 (start_ts=10)
    participant RG as RowGroup (RowVersionManager)
    participant T2 as Txn 2 (start_ts=11)
    T1->>RG: UPDATE row 5 -> writes delta to UpdateSegment + UndoBuffer
    T2->>RG: SELECT row 5 -> checks RowVersionManager (version_ts=T1 uncommitted)
    RG-->>T2: Reads original base ColumnSegment value
    T1->>RG: COMMIT (commit_id=12)
    T2->>RG: SELECT row 5 (same Snapshot ts=11 < 12)
    RG-->>T2: Still reads original value!
    Note over T1,T2: If T2 also updates row 5 -> Optimistic conflict aborts T2!
```

**Diagram Explanation:** HyPer-style optimistic MVCC (`duck_transaction_manager.cpp`, `row_version_manager.cpp`, `update_segment.cpp`). Base columnar segments remain immutable and compressed; updates/deletes are stored in compact delta structures (`UpdateSegment`, `ChunkInfo`) and garbage-collected when no active transaction can see older versions.

---

## 18. Locking and Deadlock Management

- **Optimistic Lock-Free Reads & Writes:** DuckDB does **not** maintain a PostgreSQL/InnoDB-style row lock table or wait-for graph deadlock detector! Readers never acquire locks; writers append to `LocalStorage` and `UndoBuffer` optimistically and validate for write-write conflicts at update/commit time—if a conflict occurs, the transaction immediately aborts (`TransactionException`) rather than blocking or deadlocking.
- **Coarse Structural Locks:** Lightweight mutexes (`storage_lock.cpp`) protect catalog/checkpoint metadata briefly.

---

## 19. Write Path and Durability

```mermaid
flowchart LR
    Write["INSERT / UPDATE / DELETE"] --> Local["LocalStorage / UpdateSegment + UndoBuffer"]
    Local --> Commit["CommitTransaction()"]
    Commit --> WAL["WriteAheadLog::Write...() -> .wal file"]
    WAL --> Flush["WAL Flush / fsync()"]
    Flush --> Merge["Merge LocalStorage into RowGroupCollection"]
    Merge --> CP["Later: CheckpointManager writes compressed blocks + truncates WAL"]
```

**Diagram Explanation:** Write path from `LocalStorage` buffering to logical WAL flush (`write_ahead_log.cpp`) and eventual columnar `CheckpointManager` compaction (`checkpoint_manager.cpp`).

---

## 20. Logging and Crash Recovery

```mermaid
flowchart TD
    Open["Open Database (.duckdb)"] --> CheckWAL{"Does .wal exist & non-empty?"}
    CheckWAL -->|No| Ready["Load Dual Header -> Ready"]
    CheckWAL -->|Yes| Replay["WALReplay::Replay()"]
    Replay --> Apply["Replay committed Table/Insert/Delete/Update WAL records"]
    Apply --> CP["Optional Checkpoint & Truncate WAL"]
    CP --> Ready
```

**Diagram Explanation:** Crash recovery via `wal_replay.cpp`. Because `CheckpointManager` uses copy-on-write dual headers on the `.duckdb` file, a crash *during* a checkpoint leaves the previous consistent header intact.

---

## 21. Memory Management

```mermaid
flowchart TD
    BM["StandardBufferManager (Unified memory_limit)"] --> Pers["Persistent Columnar Blocks (256 KiB)"]
    BM --> Temp["TemporaryMemoryManager (HashJoin, HashAgg, Sort)"]
    Temp -->|Exceeds limit| Spill["TemporaryFileManager (.tmp spill to disk)"]
    Arena["ArenaAllocator (Per-Query / Per-Operator Bump Allocator)"] --> Exec["Execution Vectors & Hash Tables"]
```

**Diagram Explanation:** Unified memory management (`standard_buffer_manager.cpp`, `temporary_memory_manager.cpp`, `arena_allocator.cpp`).

- **ArenaAllocator (`arena_allocator.cpp`):** Fast bump-pointer allocator for query-scoped metadata and hash-table payloads, avoiding `malloc`/`free` contention across worker threads.
- **Out-of-Core Spilling:** Unlike early in-memory OLAP engines (e.g., MonetDB), DuckDB's `TemporaryMemoryManager` dynamically budgets memory across concurrent operators and spills partitioned hash tables, aggregates, and radix-sort runs to `.tmp` files via `TemporaryFileManager` (`temporary_file_manager.cpp`).

---

## 22. Buffer and Cache Architecture

```mermaid
flowchart LR
    Pin["Pin Block / Segment"] --> BM["StandardBufferManager (Eviction Queue)"]
    BM -->|In-Memory Hit| Handle["Return BufferHandle"]
    BM -->|Miss| Source{"Local or Remote?"}
    Source -->|Local .duckdb| BlockMgr["SingleFileBlockManager (256 KiB Block)"]
    Source -->|Remote S3/HTTP| ExtCache["ExternalFileCache (Byte-Range Cache)"]
    BlockMgr --> Handle
    ExtCache --> Handle
```

**Diagram Explanation:** Buffer pinning and eviction flow across `StandardBufferManager`, `SingleFileBlockManager`, and `ExternalFileCache`.

- **StandardBufferManager (`standard_buffer_manager.cpp`):** Allocates fixed 256 KiB blocks (`BLOCK_ALLOC_SIZE`) and variable-sized temporary buffers under a single `memory_limit` (defaulting to ~80% of system RAM). Uses an eviction queue with pin counts (`BufferHandle`) and `ExternalFileCache` (`src/storage/external_file_cache/`) to cache remote Parquet/S3 byte ranges across queries.

---

## 23. Parallelism and Scheduling

```mermaid
flowchart TB
    Meta["MetaPipeline (DAG of Pipelines)"] --> Pipe["Pipeline (Source -> Operators -> Sink)"]
    Pipe --> Tasks["PipelineTasks (Morsels = RowGroup Slices)"]
    Tasks --> Queue["TaskScheduler ConcurrentQueues"]
    Queue --> T1["Worker Thread 1 (ThreadContext)"]
    Queue --> T2["Worker Thread 2 (ThreadContext)"]
    Queue --> T3["Worker Thread N (ThreadContext)"]
    T1 --> SinkLocal["Thread-Local Sink State"]
    T2 --> SinkLocal
    T3 --> SinkLocal
    SinkLocal --> Combine["Combine() -> Finalize()"]
```

**Diagram Explanation:** Morsel-driven parallelism (`src/parallel/task_scheduler.cpp`, `pipeline.cpp`, `meta_pipeline.cpp`).

- **Morsel-Driven Scheduling:** Inspired by HyPer (Leis et al., SIGMOD 2014), DuckDB never partitions work statically upfront across cores. Instead, `PipelineTask`s pull small morsels (e.g., a subset of a 122,880-row `RowGroup`) from `TaskScheduler` queues. Faster or uncontended cores naturally steal more morsels, eliminating straggler skew.
- **No Mid-Pipeline Synchronization:** Threads operate purely on thread-local `OperatorState` and `Sink` states during `ExecutePushInternal()`, synchronizing only at `Combine()`/`Finalize()` pipeline boundaries.

---

## 24. CPU and Hardware Optimizations

- **SIMD & Auto-Vectorization:** Tight, branchless loops over `STANDARD_VECTOR_SIZE = 2048` contiguous arrays allow C++ compilers (Clang/GCC) to emit AVX2/AVX-512/NEON SIMD instructions automatically without brittle hand-written intrinsics for every type.
- **Zero-Copy Selection Vectors (`SelectionVector`):** Filters do not copy surviving rows; they produce a 16-bit index array (`sel_vector`) wrapped in a `DICTIONARY_VECTOR`, preserving L1 cache bandwidth.
- **Compressed Execution:** `FSST_VECTOR` and `CONSTANT_VECTOR` allow predicates and projections to execute directly on compressed/constant representations.

---

## 25. Scalability

- **Vertical Scalability:** Scales linearly across all CPU cores on a single machine (8 to 128+ cores) via lock-free morsel-driven parallelism and out-of-core disk spilling (`TemporaryFileManager`) for datasets larger than RAM.
- **Horizontal Scalability:**
  - **Native:** Single-node by design; reads/writes partitioned Parquet/Iceberg/Delta/DuckLake datasets on S3/GCS/Azure in parallel (`httpfs`). DuckDB 2.0 adds `CONNECT` remote catalog routing (`client_context.cpp:758`) and `Quack` multi-process concurrent writes on a single host.
  - **External Ecosystem:** Distributed multi-node execution is NOT native to core DuckDB; cloud services like **MotherDuck** or distributed frameworks (Ray/Spark + DuckDB) handle multi-node orchestration.

---

## 26. Replication, 27. High Availability, and 28. Backup and Restore

```mermaid
flowchart LR
    DB["Live DuckDB (.duckdb)"] -->|"EXPORT DATABASE / COPY TO Parquet"| Bak["Parquet / SQL Snapshot"]
    DB -->|"ATTACH + CHECKPOINT"| Lake["DuckLake / Iceberg / S3"]
    DB -->|"Quack (DuckDB 2.0)"| MultiProc["Multi-Process Local Coordination"]
```

**Diagram Explanation:** DuckDB's analytical backup and lakehouse integration model.

- **Replication & HA:** As an embedded analytical engine, DuckDB does **not** implement native primary/standby streaming replication, consensus failover, or synchronous quorum commits (unlike PostgreSQL or MySQL). Durability relies on single-node `.wal` + atomic `CheckpointManager` dual-header writes, or writing directly to cloud object-store lakehouse formats (DuckLake, Iceberg).
- **Backup & Restore:** `EXPORT DATABASE` / `IMPORT DATABASE` exports schemas and tables to Parquet/CSV + SQL scripts, or `ATTACH` + `COPY FROM DATABASE` snapshots consistent MVCC views.

---

## 29. OLTP and OLAP Workload Characteristics

- **OLAP Strengths:** Columnar I/O (reading only projected columns), Zone Map pruning, lightweight compression (ALP/FSST/Bitpacking), L1-resident 2048-row vectorized execution, and morsel-driven multi-core scaling deliver 10x–100x speedups over row-oriented Volcano engines on aggregations, scans, and star-schema joins.
- **OLTP Limitations:** Single-row `INSERT`/`UPDATE` statements incur higher per-statement overhead than PostgreSQL/MySQL; optimistic MVCC aborts conflicting concurrent writers instead of queuing them on row locks; and frequent tiny commits fragment `RowGroup`s until `CHECKPOINT` compacts them.

---

## 30. Advanced Optimizations

| Layer | Bottleneck | Optimization | Implementation | Trade-offs |
|---|---|---|---|---|
| **Execution** | Branch misprediction & tuple-at-a-time overhead | 2048-row `DataChunk` + `SelectionVector` zero-copy filtering | `vector.hpp`, `pipeline_executor.cpp` | Higher per-operator memory footprint for small 1-row queries |
| **Optimizer** | Suboptimal join orders on complex/outer joins | **DPHyp** hypergraph dynamic programming + HLL stats | [`dphyp_enumerator.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/optimizer/join_order/dphyp_enumerator.cpp) | Exponential worst-case on huge join graphs (falls back to greedy) |
| **Storage** | String & floating-point I/O + decompression CPU | **FSST** string compression & **ALP** float compression | [`src/storage/compression/`](https://github.com/duckdb/duckdb/tree/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/storage/compression) | Compression CPU cost during `CHECKPOINT` |
| **Parallelism** | Core underutilization from skewed partitions | Morsel-driven work stealing (`PipelineTask` queues) | [`task_scheduler.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/parallel/task_scheduler.cpp) | Non-deterministic output order without explicit `ORDER BY` |
| **Memory** | OOM crashes on larger-than-RAM joins/sorts | Dynamic `TemporaryMemoryManager` + disk spilling | `temporary_file_manager.cpp` | Disk I/O overhead when exceeding `memory_limit` |

---

## 31. Extensibility and Plugin Architecture

- **Extension Manager (`src/main/extension_manager.cpp`):** Supports statically linked and dynamically loaded signed extensions (`.duckdb_extension`) via `INSTALL` / `LOAD`.
- **Pluggable Interfaces:** Table functions (`parquet_scan`, `read_csv`), scalar/aggregate functions, optimizer rules, storage/catalog extensions (`postgres_scanner`, `sqlite_scanner`, `iceberg`, `ducklake`), and secret providers (`httpfs`).

---

## 32. Security Architecture

- **In-Process Trust:** Because DuckDB runs inside the host process, there is no network socket or SQL user/role ACL system; the host OS user's permissions govern file access.
- **Hardening:** `enable_external_access = false` and `allowed_paths` sandbox file/network access for untrusted SQL; `SecretManager` isolates cloud credentials; `lock_configuration = true` prevents runtime `SET` tampering.

---

## 33. Observability and Performance Diagnostics

- **`EXPLAIN ANALYZE` & `QueryProfiler` (`src/main/query_profiler.cpp`):** Captures per-operator timing, cardinality, CPU cycles, and pipeline metrics in JSON/tree formats.
- **Pragma & Table Functions:** `PRAGMA database_size`, `duckdb_memory()`, `duckdb_temporary_files()`, and structured `src/logging/` subsystem.

---

## 34–37. Historical Architectural Decisions, Problems, Responses, and Trade-offs

| Dimension | Decision 1: In-Process Embedded Engine | Decision 2: Pull-Based -> Push-Based Pipelines (2021) | Decision 3: Single-Writer File Lock -> Quack (2026) |
|---|---|---|---|
| **Original Decision** | Embed inside host process with zero server daemon. | Initially used pull-based vectorized Volcano iterators (2019). | Exclusive OS file lock for write access on `.duckdb` files. |
| **Original Motivation** | Eliminate IPC/serialization bottlenecks with Python/R. | Textbook simplicity; easy to prototype. | Prevent multi-process file corruption without a daemon. |
| **Emerging Limitation** | Hard to share one DB across multiple worker processes (e.g., Gunicorn). | Pull model complicated parallel scheduling and caused control-flow overhead across threads. | Multi-process web apps or concurrent ETL pipelines hit file-lock errors. |
| **Engineering Response** | `DBInstanceCache` + Zero-copy Arrow; DuckDB 2.0 `CONNECT`. | Rewrote executor in 2021 into push-based `PipelineExecutor` + `TaskScheduler` morsel parallelism. | DuckDB 2.0 introduced **Quack** for multi-process concurrent writes. |
| **Remaining Trade-off** | Not a drop-in multi-tenant network OLTP server. | Blocking operators (`Sink`s) must materialize state in memory/temp disk. | `Quack` is newer (2.0) and has constraints (e.g., parameter binding limits). |

---

## 38. Lessons for Database Architects

1. **Vectorization (2048 rows) beats both tuple-at-a-time and full-column materialization:** It amortizes interpreter overhead while keeping working sets inside CPU L1/L2 cache.
2. **Push-based pipelines simplify parallelism:** Separating `Source -> Operator -> Sink` decouples operator logic from thread scheduling (`TaskScheduler`), making morsel-driven work stealing clean and lock-free.
3. **Reuse proven components selectively:** Embedding PostgreSQL's parser (`libpg_query`) saved years of SQL grammar engineering while allowing DuckDB to innovate completely on optimization, execution, and storage.

---

## 39. Complete End-to-End System Orchestration

```mermaid
sequenceDiagram
    participant App as Python / C++ App
    participant CC as ClientContext
    participant Opt as Optimizer (DPHyp)
    participant TS as TaskScheduler
    participant Pipe as PipelineExecutor
    participant Stor as RowGroup / BufferMgr
    App->>CC: SELECT region, SUM(amt) FROM sales GROUP BY region
    CC->>CC: libpg_query Parse -> Binder
    CC->>Opt: RunBuiltInOptimizers() (Filter/Proj Pushdown)
    Opt-->>CC: PhysicalPlan -> MetaPipeline
    CC->>TS: Schedule PipelineTasks (Morsels of RowGroups)
    TS->>Pipe: Worker Threads execute ExecutePushInternal()
    Pipe->>Stor: Read compressed ColumnSegments (Zone Map pruned)
    Stor-->>Pipe: DataChunks (2048 rows)
    Pipe->>Pipe: Thread-local HashAggregate Sink -> Combine -> Finalize
    Pipe-->>CC: Result DataChunks
    CC-->>App: Zero-copy Arrow / QueryResult
```

**Diagram Explanation:** End-to-end orchestration of an analytical `GROUP BY` query from host application call through `DPHyp` optimization, `TaskScheduler` morsel dispatch, compressed columnar `RowGroup` scan, and `DataChunk` aggregation.

---

## 40. Conclusion: The Complete Architectural Picture

### A. Architectural Identity
DuckDB is an in-process, columnar, vectorized analytical database engine built for single-node analytical throughput and zero-friction embeddability. Its architectural identity is defined by the synthesis of three ideas: (1) running directly inside the host application's address space without a network server, (2) executing queries as push-based pipelines over cache-resident 2,048-row columnar `DataChunk`s with morsel-driven parallelism, and (3) storing persistent data in compressed 122,880-row `RowGroup`s protected by HyPer-style optimistic MVCC.

### B. System Orchestration
A DuckDB lifecycle begins when the host process constructs `DuckDB(path)` (`src/main/database.cpp`), initializing `DatabaseInstance` with a `DuckCatalog`, `StandardBufferManager`, `DuckTransactionManager`, and `TaskScheduler` thread pool. Each `Connection` opens a `ClientContext` (`src/main/client_context.cpp`). When SQL arrives, `libpg_query` parses it into `SQLStatement`s, `Binder` resolves catalog metadata into `LogicalOperator`s, `Optimizer::RunBuiltInOptimizers()` applies algebraic rewrites and `DPHypEnumerator` join ordering, and `PhysicalPlanGenerator` decomposes the plan into `MetaPipeline`s of `Source -> Operator -> Sink` stages. `TaskScheduler::ExecuteForever()` dispatches `PipelineTask` morsels across all CPU cores, streaming compressed `ColumnSegment`s through `DataChunk`s and merging thread-local `Sink` states into a `QueryResult`.

### C. Internal Component Relationships
- **Parser & Binder:** `libpg_query` decouples SQL syntax compatibility from DuckDB's internal `LogicalOperator` algebra; `Binder` bridges them using `DuckCatalog`.
- **Optimizer & Storage Statistics:** `Optimizer` propagates column min/max statistics (`table_statistics.cpp`) from `RowGroup` Zone Maps to prune segments and push filters/projections down to scans before execution begins.
- **Executor & Memory:** `PipelineExecutor` operates on `DataChunk`s allocated from `ArenaAllocator`s and `StandardBufferManager`, while `TemporaryMemoryManager` dynamically budgets memory for blocking `Sink`s (`HashJoin`, `HashAggregate`, `Sort`) and spills to `TemporaryFileManager` when `memory_limit` is approached.
- **Transactions & Columnar Storage:** `DuckTransactionManager` keeps base `ColumnSegment`s immutable and compressed by isolating uncommitted/recent modifications in `LocalStorage`, `UpdateSegment`, and `UndoBuffer`s.

### D. Architectural Strengths
1. **CPU & Cache Efficiency:** 2,048-row vectors fit in L1/L2 cache, enabling compiler SIMD auto-vectorization and eliminating per-tuple virtual dispatch overhead.
2. **Zero-Copy Host Integration:** Sharing the host process address space eliminates TCP/wire-protocol serialization, enabling zero-copy Arrow/NumPy/Pandas interchange.
3. **Adaptive Multi-Core Scaling:** Morsel-driven work stealing in `TaskScheduler` balances skewed data across all cores without static partitioning.
4. **Storage Density:** Per-segment adaptive compression (ALP, FSST, Bitpacking, RLE) dramatically reduces disk and memory bandwidth for analytical scans.

### E. Architectural Weaknesses
1. **Not Built for High-Concurrency OLTP:** Optimistic MVCC aborts conflicting writers rather than queuing on row locks, and single-row point mutations are far slower than B-tree/heap row stores.
2. **No Native Distributed Execution or HA Replication:** Scaling beyond a single machine's CPU/disk or surviving host failure requires external lakehouse formats (DuckLake/Iceberg) or cloud layers (MotherDuck).
3. **Process-Shared Fate:** In embedded mode, an out-of-memory or host crash affects the embedding application directly (though `memory_limit` and spilling mitigate OOMs).

### F. Historical Consequences
Rejecting MonetDBLite's server-retrofitting path in 2018 forced DuckDB to enforce strict embeddability (no `exit()`, no global signals), which propelled its viral adoption in Python/R data science. Similarly, abandoning pull-based Volcano execution in 2021 in favor of push-based `PipelineExecutor`s unlocked modern morsel-driven parallelism and out-of-core sorting/hashing. Most recently, the single-writer file-lock limitation motivated DuckDB 2.0's `Quack` multi-process coordination and `CONNECT` remote execution chokepoint.

### G. Performance Characteristics
DuckDB dominates single-node OLAP: multi-gigabyte/terabyte Parquet/S3 or native `.duckdb` scans, complex multi-way joins, window functions, and `GROUP BY` aggregations. It is bottlenecked on high-frequency, concurrent single-row OLTP updates with write contention.

### H. Scalability Characteristics
Vertically, DuckDB scales to 100+ cores and larger-than-RAM datasets via morsel-driven parallelism and `TemporaryFileManager` spilling. Horizontally, core DuckDB is single-node; multi-node scale relies on external orchestration or MotherDuck.

### I. Hardware Implications
DuckDB is explicitly co-designed with modern hardware: 2,048-row vectors target L1/L2 CPU caches; branchless loops target superscalar pipelines and SIMD units; `RowGroup`s (122,880 rows) amortize NVMe/S3 read latencies; and `ArenaAllocator` avoids multi-core `malloc` lock contention.

### J. Engineering Lessons
- **Co-design execution and storage:** Columnar compression (FSST, Dictionary) is most effective when the execution engine can operate directly on compressed/dictionary vectors (`DICTIONARY_VECTOR`, `FSST_VECTOR`).
- **Make out-of-core spilling a first-class citizen:** Pure in-memory analytical engines hit a cliff at RAM capacity; unified buffer management (`StandardBufferManager` + `TemporaryFileManager`) provides graceful degradation.

### K. Final Mental Model
Think of DuckDB as a **high-speed, multi-core analytical assembly line embedded directly inside your application**: data sits compressed in 122,880-row columnar `RowGroup`s, gets sliced into cache-sized 2,048-row `DataChunk`s, and is pushed by `TaskScheduler` worker threads through SIMD-friendly `Source -> Operator -> Sink` pipelines—with optimistic `UndoBuffer`s keeping concurrent transactions isolated without ever touching a lock table.

---

## Source-Code Reference Table

| Subsystem | File | Key Symbols | Link |
|---|---|---|---|
| Entry & Instance | `src/main/database.cpp` | `DuckDB::DuckDB`, `DatabaseInstance::Initialize` | [`database.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/main/database.cpp) |
| Client Context | `src/main/client_context.cpp` | `RunStatementInternal`, `SubmitStatement` | [`client_context.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/main/client_context.cpp) |
| Optimizer | `src/optimizer/optimizer.cpp` | `Optimizer::RunBuiltInOptimizers` | [`optimizer.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/optimizer/optimizer.cpp) |
| Join Ordering | `src/optimizer/join_order/dphyp_enumerator.cpp` | `DPHypEnumerator` | [`dphyp_enumerator.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/optimizer/join_order/dphyp_enumerator.cpp) |
| Executor | `src/parallel/executor.cpp` | `Executor::Initialize` | [`executor.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/parallel/executor.cpp) |
| Pipeline Exec | `src/parallel/pipeline_executor.cpp` | `PipelineExecutor::Execute`, `ExecutePushInternal` | [`pipeline_executor.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/parallel/pipeline_executor.cpp) |
| Task Scheduler | `src/parallel/task_scheduler.cpp` | `TaskScheduler::ExecuteForever` | [`task_scheduler.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/parallel/task_scheduler.cpp) |
| Vector Size | `src/include/duckdb/common/vector_size.hpp` | `STANDARD_VECTOR_SIZE` (`2048U`) | [`vector_size.hpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/include/duckdb/common/vector_size.hpp) |
| Storage Info | `src/include/duckdb/storage/storage_info.hpp` | `DEFAULT_ROW_GROUP_SIZE` (`122880ULL`) | [`storage_info.hpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/include/duckdb/storage/storage_info.hpp) |
| Transactions | `src/transaction/duck_transaction_manager.cpp` | `StartTransaction`, `CommitTransaction` | [`duck_transaction_manager.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/transaction/duck_transaction_manager.cpp) |
| ART Index | `src/execution/index/art/art.cpp` | `ART` | [`art.cpp`](https://github.com/duckdb/duckdb/blob/d9a13d1b8b40f342a6661eded0831c4f7b24d62a/src/execution/index/art/art.cpp) |
