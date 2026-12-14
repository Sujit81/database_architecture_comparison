# DuckDB Source-Code Investigation Notes
Commit: `d9a13d1b8b40f342a6661eded0831c4f7b24d62a` (`main`, post-DuckDB 2.0.1 LTS)
Repo: `https://github.com/duckdb/duckdb`

## 1. Entry Points, Embedded & Client/Server Architecture
- `src/main/database.cpp`: `DuckDB::DuckDB(const char *path, DBConfig *new_config)` (`database.cpp:420`) -> `DatabaseInstance::Initialize()` (`database.cpp:322`) -> `DatabaseInstance::InitializeInstance()` (`database.cpp:353`). Zero external dependencies, no signal hijacking, no `exit()`, in-process library (`C/C++` API in `src/main/capi/`).
- `src/main/client_context.cpp`: `ClientContext::ParseStatementsInternal` (`client_context.cpp:496`, uses PostgreSQL's `libpg_query` C++ port in `third_party/libpg_query`), `ClientContext::RunStatementInternal` (`client_context.cpp:735`), `ClientContext::SubmitStatement` (`client_context.cpp:752`) including DuckDB 2.0's `CONNECT` remote catalog chokepoint (`RemoteExecute`).
- `src/main/db_instance_cache.cpp`: `DBInstanceCache` allows sharing a single `DatabaseInstance` across multiple connections in the same process.
- DuckDB 2.0 ("Cinnamon Teal"): Introduced `Quack` (multi-process concurrent writes / server mode), `VARIANT` type (`variant_column_data.cpp`), triggers, `NEAREST` joins, async S3 I/O.

## 2. Query Processing Pipeline & Optimizer
- `ClientContext` -> `Parser` (`libpg_query`) -> `Binder` (`src/planner/binder/`) -> `Optimizer::RunBuiltInOptimizers()` (`src/optimizer/optimizer.cpp:149`) -> `PhysicalPlanGenerator` (`src/execution/physical_plan_generator.cpp`) -> `Executor::Initialize()` (`src/parallel/executor.cpp:256`).
- `src/optimizer/rule/`: 30+ expression/logical rewrite rules (`constant_folding.cpp`, `distributivity.cpp`, `like_optimizations.cpp`, `join_dependent_filter.cpp`, etc.).
- `src/optimizer/join_order/`: `JoinOrderOptimizer` (`join_order_optimizer.cpp`), `DPHypEnumerator` (`dphyp_enumerator.cpp`) implementing Moerkotte & Neumann's **DPHyp** dynamic programming over hypergraphs for complex/non-inner joins, plus HyperLogLog cardinality estimation.

## 3. Execution Engine & Parallelism
- **Push-Based Vectorized Pipeline Execution**:
  - `src/parallel/executor.cpp`, `src/parallel/pipeline.cpp`, `src/parallel/pipeline_executor.cpp` (`PipelineExecutor::Execute`, `ExecutePushInternal`), `src/parallel/meta_pipeline.cpp`.
  - Operators are `PhysicalOperator`s split into **Source** (`GetData`), **Operator** (`Execute`), and **Sink** (`Sink`, `Combine`, `Finalize`) — pipeline breakers like `HashJoin` build, `HashAggregate`, `Order` (Sort).
  - Data flows in `DataChunk`s containing `Vector`s of up to `STANDARD_VECTOR_SIZE = 2048U` (`src/include/duckdb/common/vector_size.hpp:16`) elements.
  - `Vector` types: `FLAT_VECTOR`, `CONSTANT_VECTOR`, `DICTIONARY_VECTOR` (selection vectors for zero-copy filtering!), `SEQUENCE_VECTOR`, `FSST_VECTOR`.
- **Morsel-Driven Parallelism**:
  - `src/parallel/task_scheduler.cpp` (`TaskScheduler::ExecuteForever` at line 203): Thread pool pulls `PipelineTask`s from concurrent queues; each task processes a "morsel" (subset of a `RowGroup`) without central scheduling or per-row locks.
  - Thread-local `Sink` states merge in `Combine()` and `Finalize()`.

## 4. Storage, Compression, Buffer Manager, ART Index
- **Columnar Storage**: `src/storage/table/row_group_collection.cpp`, `row_group.cpp`, `column_data.cpp`, `column_segment.cpp`.
  - `DEFAULT_ROW_GROUP_SIZE = 122880ULL` (`src/include/duckdb/storage/storage_info.hpp:23`, 60 * 2048 rows).
  - Each column in a `RowGroup` is stored in `ColumnSegment`s with min/max **Zone Maps** (`table_statistics.cpp`) for segment-level pruning during scans.
- **Lightweight Compression (`src/storage/compression/`)**: `bitpacking.cpp`, `rle.cpp`, `dictionary_compression.cpp`, `fsst.cpp` / `dict_fsst.cpp` (Fast Symbol Table for strings), `alp` / `alprd.cpp` (Adaptive Lossless floating-Point), `chimp` / `patas.cpp`, `roaring` (validity bitmaps), `zstd.cpp`.
- **Buffer & Block Manager**: `src/storage/standard_buffer_manager.cpp`, `single_file_block_manager.cpp`, `temporary_file_manager.cpp` (out-of-core spilling for HashJoin, HashAggregate, Sort).
- **Indexing (`src/execution/index/art/`)**: Adaptive Radix Tree (`ART`, `art.cpp`, `node48.cpp`, `node256.cpp`, `art_key.cpp`) for point lookups, primary/unique constraints, and selective filters; Zone Maps handle range scans.

## 5. Transactions, Optimistic MVCC, WAL & Recovery
- `src/transaction/duck_transaction_manager.cpp` (`StartTransaction` at line 84, `CommitTransaction` at line 420), `duck_transaction.cpp`, `undo_buffer.cpp`, `commit_state.cpp`, `rollback_state.cpp`.
- **Optimistic MVCC (HyPer-style / Neumann et al. 2015)**:
  - Each `RowGroup` tracks `RowVersionManager` (`row_version_manager.cpp`) + `UpdateSegment` (`update_segment.cpp`) for uncommitted/recent version deltas, keeping base columnar segments untouched!
  - `UndoBuffer` stores transaction-local undo records; conflicts on the same row abort the second writer (optimistic validation).
- **WAL & Checkpointing**: `src/storage/write_ahead_log.cpp`, `wal_replay.cpp`, `checkpoint_manager.cpp`. Logical/row-level WAL records flushed on commit; `CheckpointManager` writes compressed columnar blocks atomically (copy-on-write block pointers in single-file storage) and truncates WAL.
