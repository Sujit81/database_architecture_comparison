# StrataDB: Architectural Blueprint for a Generic, Multi-Model, High-Reliability Database Engine in Rust

**Date:** 2026-12-14  
**Architectural Lineage:** Synthesized from direct source-code investigations of **PostgreSQL** ([`1b7e95c`](../postgresql/postgresql_architecture_deep_dive.md)), **DuckDB** ([`d9a13d1`](../duckdb/duckdb_architecture_deep_dive.md)), and **MySQL / InnoDB** ([`4573da3`](../mysql/mysql_architecture_deep_dive.md)), and the [Cross-Database Comparative Analysis](../comparative/database_architecture_comparative_analysis.md).

---

## 1. Executive Vision & Design Thesis

Modern data infrastructure suffers from a chronic **"Engine Sprawl" tax**: organizations maintain PostgreSQL or MySQL for OLTP, MongoDB for evolving JSON documents, Neo4j or TigerGraph for multi-hop graph traversals, DuckDB or ClickHouse for analytical OLAP, and specialized vector/full-text engines for AI search—glued together by fragile CDC pipelines, duplicated security policies, and eventual consistency bugs.

This blueprint proposes **StrataDB**, a generic, multi-model, multi-workload (HTAP) database system engineered in **Rust** around four non-negotiable engineering objectives:

1. **Multi-Model Native Performance (Not Emulation):** First-class support for **Relational (SQL)**, **Document (Mongo-style JSON/Variant)**, **Property Graph (Cypher/GQL)**, **Key-Value**, **Time-Series**, and **Vector/Full-Text** workloads without paying $O(\log N)$ join penalties per graph hop or full-document deserialization penalties on analytics.
2. **Low Code Maintenance (<100k Core LOC):** Instead of maintaining $N$ separate query optimizers, storage engines, and transaction managers, StrataDB uses a **Unix/Linux-inspired Microkernel + Composable Operator Pipeline** design: all query languages lower to **one Algebraic Intermediate Representation (IR)**, execute over **one zero-copy vectorized pipe ABI**, and persist via **one unified 64-bit MVCC + WAL microkernel**.
3. **Multi-Load Isolation (True HTAP):** Simultaneous low-latency point OLTP, heavy OLAP scans, graph traversals, and continuous ingestion without analytical queries blowing out OLTP tail latency (`p99`).
4. **Extreme Reliability & Deterministic Failure Recovery:** Compile-time Rust invariants (typestate transactions, lifetime-checked buffer-frame pin guards), a single unified WAL (eliminating MySQL's dual-log 2PC overhead), hardware CRC32C checksums, and **Deterministic Simulation Testing (DST)** where the entire engine runs under deterministic fault injection.

---

## 2. Synthesis of Architectural Lessons: Adopt vs. Reject

Every core architectural decision in StrataDB directly addresses strengths and failure modes verified in the PostgreSQL, DuckDB, and MySQL source codebases:

| Architectural Area | Lesson from PostgreSQL (`1b7e95c`) | Lesson from DuckDB (`d9a13d1`) | Lesson from MySQL / InnoDB (`4573da3`) | StrataDB Decision (Rust) |
|---|---|---|---|---|
| **Process & Threading** | **Reject** `fork()` per connection (`BackendStartup` memory bloat & local `relcache` duplication). | **Adopt** single-process worker pool (`TaskScheduler`) + embedded capability. | **Adopt** shared in-process Buffer Pool; **Reject** single-threaded `SELECT` (`RowIterator`). | **Hybrid Thread-per-Core + Cooperative Morsel Pool** (`io_uring` per core + lock-free analytical work stealing). |
| **Execution Engine** | **Reject** tuple-at-a-time pull (`ExecProcNode`); **Adopt** flat compiled expressions (or JIT). | **Adopt** push-based 2,048-row `DataChunk` pipelines + `SelectionVector`. | **Reject** pull-based `TABLE::record[0]` row loops & `handler` virtual-call tax per row. | **Unix-Pipe Composable Sync Vector Kernels** (`VectorBatch` of 2,048 rows) + **Fast-Path OLTP Bypass** for 1-row PK lookups. |
| **Optimizer** | **Adopt** `EquivalenceClass` deduction & rich cost model; **Reject** GEQO randomness at 12+ tables. | **Adopt** **DPHyp** hypergraph DP + subquery unnesting + Zone Map pruning. | **Adopt** unified `AccessPath` plan IR decoupling optimizer from executor. | **One `DPHyp` + WCOJ (Worst-Case Optimal Join) Optimizer** over a unified Substrait-like IR for SQL, MQL, and Graph. |
| **Storage Layout** | **Reject** 23B tuple headers & TOAST kludge on 8 KiB fixed pages. | **Adopt** compressed PAX `RowGroup`s (`ALP`, `FSST`, `Bitpack`, `Roaring`) & Zone Maps. | **Adopt** clustered B+Tree fast point lookups; **Reject** secondary index double-lookups everywhere. | **Dual-Format HTAP Substrate** over **Umbra-style Variable-Size Pages**: L0 MVCC B-link Tree (hot writes) -> L1 PAX Columnar + Shredded JSON + CSR Graph blocks (cold/warm). |
| **MVCC & GC** | **Reject** in-heap dead tuple bloat, `VACUUM` storms, and 32-bit `XID` wraparound freezing. | **Reject** optimistic-only write aborts on concurrent OLTP updates; **Adopt** immutable base segments + deltas. | **Adopt** in-place updates + undo deltas (no heap bloat); **Reject** long-txn HLL undo stalls on shared tablespaces. | **64-bit Epoch MVCC + In-Memory Version Deltas + Hybrid Locking** (pessimistic row locks on hot keys, lock-free reads, Epoch-Based Reclamation). |
| **WAL & Crash Recovery** | **Adopt** **Single Unified WAL** + Group Commit; **Adopt** `io_uring` AIO & Direct I/O (`storage/aio/`). | **Adopt** copy-on-write dual-header atomic checkpoints + unified `memory_limit` spilling. | **Reject** dual-log (`binlog` + `redo`) requiring internal 2PC (`ordered_commit`). | **Single Sharded Lock-Free WAL (`io_uring` Direct I/O)** + CDC logical extraction + Doublewrite/FPI torn-page defense. |
| **Extensibility** | **Adopt** catalog-driven extensibility; **Reject** unsafe C `.so` extensions crashing the kernel. | **Adopt** clean signed extension loading (`ExtensionManager`) & Arrow zero-copy. | **Reject** `handler` ABI boundary forcing dual catalogs (`.frm` era) and dual logs. | **Static Rust Traits** for internal modules + **WebAssembly (WASM Component Model)** sandboxing for user UDFs & custom types. |

---

## 3. Evaluation of Architectural Paradigms

Before locking into a design, we evaluate five fundamental architectural approaches—explicitly examining why a literal Linux OS-pipe model (`grep | sort`) is instructive conceptually yet flawed physically if taken verbatim:

### Approach A: Literal Unix-Pipe Multi-Process Model (`scan | filter | sort` via OS Pipes)
- **Concept:** Each operator runs as an independent OS process communicating via OS pipes (`pipe()`/`splice()`) or Unix sockets.
- **Why It Fails for High-Speed Databases:** Even with zero-copy `vmsplice()`, crossing kernel syscall boundaries per batch, context-switching between processes, and lacking shared buffer pool pointers destroys CPU L1/L2 cache locality and adds microseconds of jitter per operator boundary—making sub-millisecond OLTP impossible.
- **What We Keep from Linux:** The **philosophical composability**—small, orthogonal, stateless/single-responsibility filters (`Source | Pipe | Sink`) connected by one universal stream contract, layered over a tiny **Microkernel** (Page Cache, VFS, Scheduler, WAL).

### Approach B: PostgreSQL-Style Multi-Process Shared Memory
- **Strengths:** Process crash isolation; battle-tested OS virtual memory protection.
- **Fatal Flaws for Multi-Load Speed:** High `fork()`/connection footprint, catalog/plan cache duplication per process, IPC overhead for parallel workers (`shm_mq`), and vulnerability to shared-memory corruption from C extensions.

### Approach C: MySQL-Style Two-Layer Pluggable Storage Engines (`handler`)
- **Strengths:** Swappable engines (InnoDB, MyRocks, Memory).
- **Fatal Flaws for Maintenance & Reliability:** Virtual dispatch per tuple kills OLAP CPU IPC; keeping `binlog` and engine `redo` consistent forces internal 2PC (`ordered_commit`); query optimizers struggle to cost opaque engine internals.

### Approach D: Pure Thread-per-Core Shared-Nothing (Seastar / Glommio) vs. Pure Morsel Stealing (DuckDB)
- **Pure Thread-per-Core:** Pins one async `io_uring` reactor per CPU core; partitions data statically by shard (`core_id = hash(key) % cores`). Eliminates cross-core mutexes completely and yields extraordinary OLTP `p99` latency—**but** struggles when an OLAP scan or skewed graph hub hits one shard harder than others!
- **Pure Work-Stealing Morsels:** Great for dynamic OLAP load balancing across cores—**but** introduces cross-core cache-line bouncing (`Arc`/locks) if mutating hot OLTP B+Tree pages from arbitrary threads.

### Approach E (Selected Blueprint): **"Microkernel + In-Process Pipe Dataflow + Hybrid Thread-per-Core / Morsel Runtime"**
StrataDB combines the best of both worlds:
1. **Hot Mutable L0 State (OLTP Writes, WAL Buffers, Locks, Hot B-link Tree Partitions):** Owned strictly via **Thread-per-Core Sharding** (`1 core = 1 io_uring ring + 1 shard owner`), eliminating cross-core lock contention on hot OLTP transactions.
2. **Cold Immutable L1 Segments (PAX Columnar RowGroups, Shredded JSON, CSR Graph Blocks):** Read-only and lock-free! Any worker core can steal immutable morsels across cores (**Cooperative Morsel Stealing**) during OLAP or Graph analytics without acquiring write latches.
3. **In-Process Zero-Copy "Pipes":** Operators are composable Rust traits streaming `VectorBatch` (2,048-row Arrow-compatible batches) directly through L1/L2 CPU cache—achieving Unix-pipe modularity at in-memory SIMD speed.

```mermaid
flowchart TB
    subgraph Frontends ["Thin Query Frontends (Compile to Unified IR)"]
        SQL["SQL Frontend (PGWire / HTTP)"]
        MQL["Mongo-Style Document API (MQL / BSON)"]
        GQL["Graph Frontend (Cypher / GQL)"]
        Arrow["Arrow Flight SQL / Embedded Rust & Python"]
    end

    SQL --> IR["Unified Logical & Physical IR (Substrait-Inspired)"]
    MQL --> IR
    GQL --> IR
    Arrow --> IR

    IR --> Opt["Unified Optimizer (DPHyp + WCOJ + Cost Model)"]
    Opt --> ExecSwitch{"Query Shape?"}
    ExecSwitch -->|"1-Row PK OLTP"| FastPath["Fast-Path Point Executor (Bypass Pipelines)"]
    ExecSwitch -->|"Analytical / Multi-Hop / Agg"| PipeExec["Composable Pipe Pipeline (Source -> Pipe -> Sink)"]

    subgraph Kernel ["StrataDB Microkernel (Shared Substrate)"]
        Sched["HTAP Scheduler (Thread-per-Core Shards + Morsel Stealing)"]
        Txn["64-bit Epoch MVCC & Hybrid Lock Manager"]
        Buf["Umbra-Style Variable-Size Buffer Pool (io_uring Direct I/O)"]
        WAL["Single Sharded WAL + Group Commit + CDC Stream"]
    end

    FastPath --> Kernel
    PipeExec --> Kernel

    subgraph Storage ["Three Orthogonal Physical Layouts Over Shared Buffer Pool"]
        L0["L0 Row / B-link Tree (Hot OLTP & Active Mutations)"]
        L1Col["L1 PAX Columnar + Shredded JSON (Zone Maps, ALP, FSST)"]
        L1Graph["L1 CSR Adjacency Blocks (Index-Free Graph Hops)"]
    end

    Kernel <--> Storage
```

**Diagram Explanation:** Complete top-down StrataDB architecture. Four thin query frontends lower into a single IR and optimizer, routing either through a zero-overhead OLTP Fast-Path or a Unix-pipe-inspired Vectorized Pipeline Executor, backed by a tiny, rock-solid Rust microkernel managing three unified storage layouts over one Buffer Pool and one WAL.

---

## 4. Why Rust? Language-Level Enablers & Engineering Guardrails

Rust is chosen not merely for "C/C++ speed without GC pauses," but because its type system prevents the exact classes of subtle concurrency, lifetime, and crash-consistency bugs that plague large C/C++ database codebases:

1. **Compile-Time Pin & Latch Safety (`PageGuard<'pool>`):**
   In PostgreSQL (`bufmgr.c`) and InnoDB (`buf0buf.cc`), forgetting to unpin a buffer or writing to a page while holding only a shared latch causes silent corruption or deadlocks caught only at runtime. In Rust, `BufferPool::pin_read(&self, page_id)` returns `ReadPageGuard<'_>` (implementing `Deref<Target=[u8]>`), and `pin_write(&self, page_id)` returns `WritePageGuard<'_>` (implementing `DerefMut`). Dropping the guard automatically releases the latch and unpins the frame via RAII—even across early returns or panics.
2. **Typestate Pattern for Transaction & WAL Invariants:**
   A transaction's lifecycle is encoded in types: `Txn<Active>` -> `Txn<Prepared>` -> `Txn<Committed>` (with `#[must_use]` and move semantics consuming the previous state). A page cannot have its LSN advanced or be marked flushable until `WalReservation::commit()` proves the log record is queued (enforcing the WAL rule at the API boundary).
3. **Zero-GC Predictable Tail Latency & Epoch-Based Reclamation (EBR):**
   Unlike JVM/Go engines that suffer stop-the-world GC pauses on 128 GiB buffer pools, Rust manages memory deterministically. Lock-free structures (B-link trees, ART indexes, MVCC version chains) reclaim retired memory via **Epoch-Based Reclamation** (`crossbeam-epoch`), giving lock-free reads with deterministic memory bounds.
4. **Rust Traps Explicitly Avoided in This Blueprint:**
   - **Trap 1 — `Arc<Mutex<T>>` Spaghetti:** Shared `Mutex`es destroy multi-core scaling (just as `log_sys->mutex` once choked InnoDB). StrataDB enforces **thread-local shard ownership** (`Rc` / `!Send` core-local structures) on hot mutable paths and message-passing (`spsc` lock-free rings) between cores.
   - **Trap 2 — `async` Overhead in Hot Vector Loops:** Making every `PipeOperator::next()` an `async fn` creates future state-machine polling overhead per batch. In StrataDB, **I/O (`io_uring`) is async at the prefetch/flush boundary, while vectorized CPU execution kernels are strictly synchronous pure functions** operating on `&mut VectorBatch`.
   - **Trap 3 — Dynamic Trait (`dyn Trait`) Monomorphization Tax:** Inner-loop expressions use **enum dispatch** (`enum PhysicalExpr { AddI64(...), ... }`) or compiled flat step bytecode (like PostgreSQL's `ExprEvalStep[]`) rather than per-element `Box<dyn Trait>` virtual calls.

---

## 5. Low-Maintenance Workspace Crate Topology

To keep total core complexity manageable and prevent circular dependencies (a chronic issue in legacy C monoliths), StrataDB is organized as a strict **acyclic Cargo workspace** of small, independently testable crates:

```mermaid
flowchart BT
    Types["strata-types (Arrow-aligned Vectors, Variant, GraphID, Error)"]
    IO["strata-io (io_uring Direct I/O + Deterministic SimIO Trait)"]
    WAL["strata-wal (Unified Log, CRC32C, Group Commit, Recovery)"]
    Buf["strata-buf (Umbra Variable-Size Buffer Pool)"]
    Txn["strata-txn (64-bit Epoch MVCC, Hybrid Lock Mgr, EBR)"]
    Store["strata-store (L0 B-link, L1 PAX+JSON Shred, L1 CSR, ART/HNSW)"]
    IR["strata-ir (Unified Logical/Physical Plan + Substrait Codec)"]
    Exec["strata-exec (Pipe Operators, Sync Vector Kernels, Morsel Scheduler)"]
    Opt["strata-opt (DPHyp, WCOJ, Zone Map & Stats Pruning)"]
    Front["strata-frontends (SQL, MQL Document, GQL Graph -> strata-ir)"]
    Wasm["strata-wasm (Sandboxed UDF/Extension Component Host)"]
    Sim["strata-sim (Deterministic Simulation & Chaos Fault Harness)"]

    IO --> Types
    WAL --> IO
    Buf --> IO
    Txn --> WAL
    Store --> Buf & Txn
    IR --> Types
    Exec --> Store & IR & Wasm
    Opt --> IR & Store
    Front --> IR
    Sim --> Front & Exec & Opt & Store & WAL
```

**Diagram Explanation:** Strictly layered Cargo workspace DAG. Every layer depends only downward; `strata-io` defines an abstract `StorageDevice` trait so `strata-sim` can swap real Linux `io_uring` for an in-memory deterministic fault-injecting simulator without changing a single line of engine code.

| Crate | Est. Size Target | Primary Responsibility |
|---|---|---|
| `strata-types` | ~4k LOC | Canonical types, 2,048-row `VectorBatch`, `SelectionVector`, binary `Variant` (JSONB/BSON), `VertexId`/`EdgeId` |
| `strata-io` | ~3k LOC | `StorageDevice` & `Clock` traits; Linux `io_uring` (`O_DIRECT`) backend + fallback POSIX + Sim backend |
| `strata-wal` | ~5k LOC | Sharded lock-free WAL buffer, CRC32C frames, Group Commit, ARIES redo/undo recovery, CDC log reader |
| `strata-buf` | ~6k LOC | Umbra-style variable-size page frames (`4 KiB`–`2 MiB` classes), pointer swizzling, scan-resistant clock-sweep/2Q |
| `strata-txn` | ~5k LOC | 64-bit epoch timestamps, in-memory delta chains, hybrid pessimistic/optimistic row locking, deadlock/wait-die |
| `strata-store` | ~18k LOC | L0 B-link Tree, L1 PAX Columnar (`ALP`, `FSST`, `Bitpack`, `Roaring`), JSON Shredder, L1 CSR Graph blocks, ART, HNSW |
| `strata-ir` | ~4k LOC | Unified algebraic nodes (`Scan`, `Filter`, `Join`, `ExpandAdj`, `UnnestPath`, `Aggregate`) + Substrait serialization |
| `strata-opt` | ~10k LOC | Rewrite rules, subquery unnesting, `DPHyp` join orderer, `WCOJ` selector, HyperLogLog + Zone Map pruning |
| `strata-exec` | ~14k LOC | Composable `Source`/`Pipe`/`Sink` operators, SIMD vector kernels, HTAP resource scheduler, disk spilling |
| `strata-frontends` | ~8k LOC | Thin parsers lowering SQL (`sqlparser-rs`), Mongo-style MQL, and Cypher/GQL into `strata-ir` |
| `strata-wasm` | ~2k LOC | `wasmtime` Component Model host for sandboxed UDFs, triggers, and custom decoders |
| `strata-sim` | ~5k LOC | Deterministic Simulation Testing (DST) seedable PRNG, clock, network partitions, torn-page/crash injection |

*Total Core Engine Budget: **~84,000 LOC**—roughly 15x–20x smaller than PostgreSQL or MySQL while covering relational, document, graph, and analytical workloads natively.*

---

## 6. Multi-Model Data Architecture (Relational, Document/Mongo, Graph, KV, Vector)

Supporting multiple data models with **low code maintenance** requires rejecting both extremes:
- **Pure Emulation (e.g., JSON inside SQL text or Graph edges inside SQL join tables)** is easy to build, but fails on performance (graph multi-hop traversals suffer $O(\log N)$ B-tree joins per hop; nested JSON scans pay parse overhead).
- **Separate Siloed Engines** deliver speed, but explode maintenance by $M \times N$ and require cross-engine 2PC.

StrataDB solves this using **One Canonical Type System + One Algebraic IR + Three Orthogonal Storage Layouts** sharing the same Buffer Pool and WAL:

```mermaid
flowchart LR
    subgraph Queries ["Multi-Model Query Frontends"]
        Q_SQL["SQL: SELECT u.name, COUNT(*) FROM users u JOIN orders o ..."]
        Q_MQL["MQL: db.events.aggregate([{$match: ...}, {$unwind: '$tags'}, {$group: ...}])"]
        Q_GQL["GQL: MATCH (a:User)-[:FOLLOWS*1..3]->(b:User) WHERE a.id = 42 RETURN b"]
    end

    Q_SQL --> IR["Unified strata-ir Algebraic Plan"]
    Q_MQL --> IR
    Q_GQL --> IR

    subgraph Ops ["Shared Pipe Operators (strata-exec)"]
        IR --> RelOps["Scan | Filter | HashJoin | HashAgg"]
        IR --> DocOps["ShreddedColScan | VariantPathExtract | Unnest"]
        IR --> GraphOps["CSRAdjExpand (Index-Free) | WCOJ (TrieJoin)"]
    end

    RelOps & DocOps & GraphOps --> Unified["Unified Buffer Pool + 64-bit MVCC + Single WAL"]
```

**Diagram Explanation:** Multi-model convergence into `strata-ir`. SQL, MongoDB-style aggregation pipelines, and Cypher/GQL graph queries share filtering, aggregation, sorting, and memory spilling operators—differing only at specialized scan/join/unnest operators over L0/L1 storage.

### 6.1 Relational Model (SQL)
- **Hot OLTP:** Stored in an **L0 Clustered MVCC B-link Tree** ordered by Primary Key (fixed/variable Umbra pages) for single-descent point reads and in-place delta updates.
- **Warm/Cold OLAP:** Compacted asynchronously into **L1 PAX Columnar RowGroups** (`122,880` rows per group, `2,048` rows per vector) with Zone Maps (`min`/`max`/`null_count`) and lightweight compression (`ALP`, `FSST`, `Bitpacking`, `RLE`).

### 6.2 Document / MongoDB-Style Model (`Variant` + Automatic JSON Shredding)
- **Canonical Binary `Variant` Format:** Documents (JSON/BSON) are ingested immediately as self-describing binary `Variant` blobs (sorted key offsets + inline primitive tags) into the L0 B-link Tree—supporting complete schema flexibility (`CREATE COLLECTION events`), ACID multi-document transactions, and secondary GIN/inverted path indexes.
- **Automatic Background JSON Shredding (Inspired by Snowflake/ClickHouse/DuckDB 2.0):** When the background compactor seals L0 documents into an L1 PAX RowGroup, it tracks field frequency across the 122,880-document batch. Any path appearing in $>20\%$ of documents with consistent/compatible types (e.g., `$.user.country: String`, `$.latency_ms: Float64`) is **automatically shredded out** into a real typed, compressed PAX column with its own Zone Map! Rare or polymorphic residual fields stay in a compact `VariantResidual` column.
- **Result:** Mongo-style schema-less ingestion at the front door, pure columnar DuckDB-grade analytics on nested JSON paths at read time—with zero user ETL or schema migrations.

### 6.3 Property Graph Model (Vertices, Edges, CSR & WCOJ)
- **Why Relational Tables Fail on Graphs:** Joining `edges` 4 times in SQL (`MATCH (a)-[:E]->(b)-[:E]->(c)-[:E]->(d)`) requires 4 B-tree index probes per vertex visited and suffers catastrophic intermediate result explosion on cyclic patterns (triangles/cliques).
- **StrataDB's Native Graph Substrate:**
  1. **Vertices (`VertexTable`):** Standard relational/document rows with a dense, compact `u64` internal `VertexId` (`(RowGroupId << 20) | Offset`) + properties (supporting hybrid Relational + Graph + JSON attributes on the same vertex!).
  2. **L0 Edge Delta + L1 CSR (Compressed Sparse Row) Adjacency Blocks:** New edges insert into a dual-key `(SrcVertexId, EdgeLabel, DstVertexId)` L0 B-link Tree (fast writes). Compaction builds immutable **CSR Adjacency Segments** inside the *exact same* Buffer Pool: an `offsets` array indexed directly by local vertex offset gives the contiguous slice of neighbor `DstVertexId`s + edge properties in $O(1)$ without B-tree probes (**index-free adjacency**)! Both forward (`out`) and reverse (`in`) CSRs are maintained for bidirectional traversals.
  3. **Worst-Case Optimal Joins (WCOJ / Leapfrog Triejoin):** For cyclic subgraph matching (triangles, cliques), the optimizer selects `WCOJ` over binary hash joins, intersecting sorted CSR neighbor lists across 3+ vertices simultaneously without materializing exploded pairwise intermediates.

### 6.4 Key-Value, Time-Series, Vector & Full-Text
- **Key-Value:** Direct fast-path `GET`/`PUT`/`DELETE` into the L0 B-link Tree (or memory-pinned ART index), bypassing SQL parsing via binary KV protocol or embedded API.
- **Time-Series:** Partitioned automatically by time buckets; L1 PAX segments apply Delta-of-Delta timestamps + Gorilla/ALP float compression + BRIN-style min/max Zone Maps.
- **Vector Search & Full-Text:** Implemented as standard **`SecondaryIndex` trait plugins** (e.g., HNSW / DiskANN graph pages + BM25 inverted posting blocks) stored inside `strata-buf` pages and updated atomically inside the *same* WAL commit. This guarantees zero drift between vector embeddings, full-text tokens, and transactional metadata!

---

## 7. Unix-Pipe Composable Execution Engine (In-Process Zero-Copy Dataflow)

Like Unix `cat | grep | awk | sort | uniq`, every analytical, document, or graph pipeline in StrataDB is composed from small, independent **Pipe Stages** connected by a single universal in-memory stream type: **`VectorBatch`** (`STANDARD_VECTOR_SIZE = 2048` rows, Arrow-aligned 64-byte buffers).

```mermaid
flowchart LR
    Src["SourceOperator (L0/L1 Scan or CSR Root)"] -->|"push &mut VectorBatch"| P1["Pipe: Filter (updates SelectionVector)"]
    P1 -->|"zero-copy SelectionVector"| P2["Pipe: PathExtract / CSRAdjExpand"]
    P2 -->|"push &mut VectorBatch"| P3["Pipe: Vectorized Project (SIMD)"]
    P3 -->|"thread-local buffer"| Sink["SinkOperator (HashAgg / HashJoinBuild / Sort)"]
    Sink -->|"combine() & finalize()"| Next["Next Pipeline / Client Stream"]
```

**Diagram Explanation:** Push-based composable pipe pipeline inspired by DuckDB's `PipelineExecutor` and Unix pipes. Non-blocking `PipeOperator`s transform batches in L1/L2 CPU cache; pipeline-breaking `SinkOperator`s accumulate thread-local state and synchronize only at `combine()`/`finalize()`.

### 7.1 Core Execution Traits (Sync Kernels + Async I/O Boundary)

Notice the deliberate separation: **I/O prefetching is async (`io_uring`), while vector kernels are strictly synchronous pure Rust functions**—eliminating `async` Future polling inside hot 2,048-row loops:

```rust
/// 2,048-row Arrow-compatible batch passed between pipe stages (Zero-Copy)
pub struct VectorBatch {
    pub len: u16,
    pub sel: SelectionVector,        // Zero-copy active row indices (avoids row copies on Filter)
    pub columns: SmallVec<[Vector; 16]>,
}

pub enum Vector {
    Flat(AlignedBuffer),             // Contiguous primitive/string offsets (SIMD-friendly)
    Constant(ScalarValue),           // 1 value broadcast logically to `len` rows
    Dictionary { indices: SelectionVector, dict: Arc<Vector> },
    Variant(VariantSlice),           // Binary JSONB/BSON residual
    AdjSlice(CsrSliceRef),           // Contiguous Graph neighbor IDs from CSR page
}

/// Non-blocking pipe stage (like `grep` or `awk`)
pub trait PipeOperator: Send + Sync {
    type LocalState;
    fn init_local(&self, arena: &BumpArena) -> Self::LocalState;
    fn execute(
        &self,
        state: &mut Self::LocalState,
        input: &VectorBatch,
        output: &mut VectorBatch,
    ) -> Result<PipeStatus, ExecError>; // Continue | NeedMoreInput | Finished
}

/// Pipeline breaker (like `sort` or `uniq -c`)
pub trait SinkOperator: Send + Sync {
    type ThreadSink;
    fn init_thread_sink(&self, mem_budget: &OperatorBudget) -> Self::ThreadSink;
    fn sink(&self, local: &mut Self::ThreadSink, batch: &VectorBatch) -> Result<(), ExecError>;
    fn combine(&self, global: &mut Self::ThreadSink, local: Self::ThreadSink) -> Result<(), ExecError>;
    fn finalize(&self) -> Result<Arc<dyn SourceOperator>, ExecError>;
}
```

### 7.2 Dual-Path Execution for True Multi-Load (Fast-Path OLTP Bypass)
A key mistake in pure analytical engines is forcing a 1-row `SELECT * FROM users WHERE id = 42` or `UPDATE accounts SET bal = bal - 10 WHERE id = 7` through pipeline compilation, morsel scheduling, and 2,048-row `VectorBatch` allocation.
- **Fast-Path Point Executor (`PlanKind::PointOltp`):** If `strata-opt` sees a single-partition Primary Key lookup/DML (or KV binary call), it bypasses `PipelineExecutor` completely—executing directly on the owning core via `L0BTree::point_get()` / `point_mutate()` in **<20 microseconds** with zero heap allocations!

---

## 8. Unified Optimizer Architecture (`DPHyp` + `WCOJ` + Adaptive Feedback)

1. **Thin Frontends Lower to One IR (`strata-frontends` -> `strata-ir`):**
   - **SQL:** Parsed via `sqlparser-rs`, bound against `Catalog` into `LogicalPlan`.
   - **Mongo-Style MQL:** Aggregation stages (`$match`, `$project`, `$unwind`, `$lookup`, `$group`, `$sort`) map 1:1 to `Filter`, `Project`, `UnnestPath`, `Join`, `Aggregate`, `Sort` in `strata-ir`!
   - **Cypher / GQL:** `MATCH` patterns lower to `VertexScan` + `ExpandAdj` + `PatternJoin` nodes in `strata-ir`.
2. **Algebraic Rewriting & Unnesting:** Constant folding, predicate pushdown into L1 Zone Maps and JSON shredded subcolumns, projection pruning (avoiding reading unused columns or unshredded JSON blobs), and Neumann-Kemper subquery unnesting.
3. **Hypergraph Join Ordering (`DPHyp`) + Worst-Case Optimal Joins (`WCOJ`):**
   - Acyclic joins (relational star/snowflake schemas) are ordered via **DPHyp** over hypergraphs (supporting bushy trees and outer/semi/anti joins cleanly, as validated in DuckDB and MySQL 8.0+).
   - Cyclic graph patterns (e.g., 3-way triangles `(a)->(b)->(c)->(a)`) trigger **WCOJ (Leapfrog Triejoin)** over sorted CSR adjacency slices, bounding runtime complexity to the AGM worst-case bound instead of $O(N^2)$ intermediate blowup.
4. **Adaptive Runtime Re-Optimization:** If actual row counts emerging from a `Pipeline` diverge from optimizer estimates by $>10\times$ at a `Sink` boundary, remaining downstream pipelines re-plan join order/build-side choice before launching!

---

## 9. Hybrid Storage, Umbra-Style Buffer Pool & Epoch MVCC

### 9.1 Umbra-Style Variable-Size Buffer Pool (`strata-buf`)
Both PostgreSQL (8 KiB fixed pages -> TOAST kludge) and InnoDB (16 KiB fixed pages -> Doublewrite + LOB overflow) pay complexity taxes for rigid single-size pages. StrataDB adopts **Umbra-style variable-size page classes** (`4 KiB`, `16 KiB`, `64 KiB`, `256 KiB`, `2 MiB` buddy-allocated inside virtual memory / `io_uring` registered buffers):
- **Small OLTP B-link tree nodes** use `4 KiB`–`16 KiB` frames for minimal write amplification.
- **Large PAX columnar segments, CSR adjacency lists, and large `Variant` documents** use contiguous `256 KiB`–`2 MiB` frames—eliminating PostgreSQL-style `pg_toast` chunking overhead!
- **Pointer Swizzling & Scan-Resistant Clock-Sweep:** Hot in-memory page IDs swizzle to direct aligned pointers (atomic tag bit); bulk OLAP scans use ring/low-priority cold slots (preventing buffer pool pollution).

### 9.2 HTAP Dual-Format Storage Lifecycle (`strata-store`)

```mermaid
flowchart LR
    Write["OLTP Writes (SQL / MQL / Graph Edges)"] --> L0["L0 Write Store: MVCC B-link Tree (4-16 KiB Pages)"]
    L0 -->|"Background Async Compactor (Non-Blocking)"| Shred["JSON Path Profiler + Columnar Encoder + CSR Builder"]
    Shred --> L1Col["L1 PAX Columnar RowGroups (ALP, FSST, Bitpack, Zone Maps)"]
    Shred --> L1Graph["L1 CSR Adjacency Blocks (Index-Free Graph Hops)"]
    L1Col & L1Graph -->|"Background Tiering"| S3["Optional Cold Object Store (Parquet / S3 Cache)"]
```

**Diagram Explanation:** Dual-format HTAP lifecycle. Hot transactions land in the write-optimized L0 B-link tree (`PointOltp` speed); background compaction continuously converts sealed batches into compressed L1 PAX columns (with automatic JSON shredding) and CSR graph adjacency blocks, optionally tiering cold partitions to S3/Parquet.

### 9.3 Hybrid 64-bit Epoch MVCC (Solving PG Bloat & DuckDB OLTP Aborts)
- **64-bit Monotonic Epoch/Timestamp IDs (`u64`):** Completely eliminates PostgreSQL's 32-bit `XID` wraparound and `VACUUM FREEZE` emergencies (at 10M txns/sec, $2^{63}$ timestamps last >29,000 years).
- **In-Memory Delta Chains + Hybrid Locking (`strata-txn`):**
  - **Reads:** Never acquire row locks (`SnapshotReadView` checks `u64` commit timestamps lock-free).
  - **Writes on Hot Keys:** Acquire lightweight core-local/partitioned pessimistic row-intent locks (`Wait-Die` deadlock prevention via `start_ts` ordering, avoiding costly wait-for graph scans!) so concurrent OLTP updates on the same row **queue cleanly** instead of aborting like DuckDB's optimistic MVCC.
  - **Version Storage:** Updates modify the L0 row pointer atomically via a compact in-memory version delta chain (no full-row heap copies or secondary index write amplification like PostgreSQL!), reclaimed continuously in the background via **Epoch-Based Reclamation (EBR)** once the oldest active `ReadView` advances.

---

## 10. Unified Write Path, Crash Recovery & Deterministic Simulation Testing (DST)

### 10.1 Single Unified Physical/Physiological WAL (Zero MySQL 2PC Tax)

```mermaid
sequenceDiagram
    participant Txn as Txn<Active>
    participant Core as Shard Core (io_uring)
    participant WAL as Unified WAL Buffer (CRC32C)
    participant CDC as Logical CDC Subscriber
    Txn->>Core: Mutate L0 Row / JSON / Graph Edge / HNSW Index
    Core->>WAL: Append Physiological Redo + Undo Delta (LSN assigned)
    Core->>WAL: Group Commit Batch -> io_uring WRITE + FDATASYNC
    WAL-->>Txn: Return Txn<Committed> (Durable)
    WAL-->>CDC: Stream committed WAL LSNs asynchronously (Replication / Kafka)
```

**Diagram Explanation:** Single unified WAL path (`strata-wal`). Unlike MySQL's split `binlog` + `redo` requiring 2PC, StrataDB writes one physical/physiological WAL used simultaneously for crash recovery, physical replication, and logical CDC decoding.

- **Torn-Page Protection:** Every page includes a hardware-accelerated `CRC32C` checksum and `page_lsn`. The first modification to any disk page after a checkpoint logs a **Full-Page Image (FPI)** (or stages dirty 16 KiB+ writes through a sequential doublewrite log when large frames are flushed), guaranteeing clean recovery even if a power outage splits a write mid-sector.
- **Crash Recovery:** On restart, `strata-wal` reads the last fuzzy checkpoint pointer, replays physiological redo records forward (`page.lsn < rec.lsn`), and rolls back uncommitted transactions using their recorded undo deltas—bringing Relational, Document, Graph CSR, and Vector indexes to an identical, transactionally consistent LSN.

### 10.2 Deterministic Simulation Testing (DST) — High Reliability at Low Maintenance Cost
The highest-ROI reliability technique in modern Rust databases (pioneered by FoundationDB and TigerBeetle): **never let core database logic call `std::time::Instant::now()`, `std::fs`, or `tokio::net` directly**. Instead, inject:

```rust
pub trait Environment: Clone + Send + Sync + 'static {
    type File: AsyncDiskFile;
    type Net: AsyncNetwork;
    fn now_nanos(&self) -> u64;
    fn rng_u64(&self) -> u64;
    fn spawn_local<F: Future<Output = ()> + 'static>(&self, fut: F);
}
```

In `strata-sim`, a single `u64` random seed drives an entire simulated multi-node cluster inside one deterministic single-threaded loop:
- Randomly injects **torn page writes, fsync reordering (lost un-synced writes on crash), disk bit-flips, clock skew, packet drops, and mid-compaction `SIGKILL` crashes**.
- Verifies strict **Linearizability / Serializability** and **zero data loss** across 100,000+ simulated crash-recovery cycles in CI in minutes—catching subtle WAL/MVCC/B-link race bugs before they ever reach production, while keeping manual test maintenance tiny.

---

## 11. Multi-Load Resource Isolation & Scheduling (HTAP Without Interference)

Running point OLTP and multi-gigabyte OLAP in the same process fails if OLAP starves CPU cores, NVMe queues, or RAM. StrataDB isolates workloads across **three explicit hardware budgets**:

```mermaid
flowchart TB
    Req["Incoming Queries"] --> Classify{"Workload Class"}
    Classify -->|"Class A: OLTP / KV (<5ms)"| HighQ["High-Priority Task Queue (70% CPU Share, Priority io_uring Lane)"]
    Classify -->|"Class B: OLAP / Graph"| MedQ["Analytical Morsel Queue (Preemptible 2048-row Quanta, Capped Mem)"]
    Classify -->|"Class C: Compaction / GC"| LowQ["Background Throttle Queue (Rate-Limited I/O Bandwidth)"]
    MedQ -->|Exceeds Operator MemoryBudget| Spill["Temp Spill Manager (ZSTD Compressed .tmp Blocks)"]
```

**Diagram Explanation:** Three-lane HTAP resource isolation inspired by Linux `cgroups` and Glommio task queues (`strata-exec`).

1. **CPU Preemption at 2,048-Row Quanta:** Analytical `PipeOperator`s yield cooperatively after every `VectorBatch` (or every ~50 microseconds), allowing High-Priority OLTP tasks on the same core to preempt analytical scans immediately.
2. **`io_uring` Priority & Rate Limiting:** OLTP point reads/WAL `fdatasync`s use `IOSQE_IO_LINK` / high-priority submission queues; compaction and cold L1 table scans share a token-bucket I/O bandwidth ceiling.
3. **Unified `MemoryBudget` & Spill-to-Disk:** Every blocking `SinkOperator` (`HashJoin`, `HashAggregate`, `Sort`) requests memory reservations from a global `MemoryTracker`; under pressure, partitioned hash buckets spill cleanly to `strata-buf` temp files (just like DuckDB's `TemporaryFileManager`) rather than crashing the server with OOM.

---

## 12. Deployment Modes, Replication, Distributed Scaling & WASM Extensions

Because the core engine is pure library crates (`strata-store` + `strata-exec` + `strata-opt`), one codebase powers **three deployment profiles**:

1. **Embedded Mode (Zero Server):** Linked directly as a Rust crate, C ABI `.so`, or Python/Node module via PyO3/N-API—sharing Arrow buffers zero-copy with Pandas/Polars (matching DuckDB's ergonomics).
2. **Single-Node Multi-Protocol HTAP Server:** Exposes **PGWire** (PostgreSQL clients/BI tools), **MongoDB Wire Protocol subset** (`OP_MSG`), **Bolt/HTTP Graph API**, and **Arrow Flight SQL** simultaneously over one shared Buffer Pool and Transaction Manager.
3. **Distributed Cluster (Shared-Nothing Raft + S3 Cold Tier):**
   - Data ranges/partitions form **Multi-Raft Consensus Groups** (replicated via `strata-wal` entries—leader WAL appends replicate via Raft before `Txn<Committed>` completes).
   - Distributed transactions across shards use **Percolator / Parallel Commit 2PC** over Raft groups.
   - Sealed immutable L1 PAX/CSR segments upload to S3/Object Storage so stateless read-only analytical compute nodes can scale elastically without copying hot OLTP state!
4. **WASM Sandboxed Extensions (`strata-wasm`):** Instead of PostgreSQL's unsafe C `.so` extensions (where a bug segfaults the whole database), user-defined functions, triggers, and custom document validators compile to **WebAssembly Components (`wasmtime`)** with strict memory/fuel caps and zero access to host memory!

---

## 13. Implementation Roadmap & Low-Maintenance Engineering Guardrails

### Phased Execution Plan
1. **Phase 1 — The Microkernel & DST Harness (Months 1–3):**
   Build `strata-types`, `strata-io` (`io_uring` + `SimIO`), `strata-wal`, `strata-buf` (variable frames + `PageGuard`), `strata-txn`, and `strata-sim`. Prove zero data loss under continuous crash-injection fuzzing before writing a single SQL parser line.
2. **Phase 2 — L0 B-link Store, Fast-Path OLTP & Vectorized Pipe Engine (Months 4–6):**
   Implement L0 MVCC B-link tree, `VectorBatch` pipe operators (`Scan`, `Filter`, `Project`, `HashJoin`, `HashAggregate`, `Sort` with spilling), and `sqlparser-rs` -> `strata-ir` + `DPHyp` optimizer + PGWire server.
3. **Phase 3 — Multi-Model Unification: Document Shredding & Graph CSR/WCOJ (Months 7–9):**
   Add binary `Variant`, background JSON Path Shredder inside L0->L1 PAX compaction, Mongo MQL lowering, L1 CSR Adjacency blocks, `WCOJ`, and Cypher/GQL lowering.
4. **Phase 4 — HTAP Isolation, WASM, CDC & Distributed Multi-Raft (Months 10–12+):**
   Add workload priority lanes, `wasmtime` UDF sandbox, WAL-based CDC streaming, Multi-Raft WAL replication, and S3 cold L1 tiering.

### Five Engineering Rules to Keep Maintenance Low Forever
1. **Zero Duplicate Engines:** Never add a storage layout that bypasses `strata-buf` or `strata-wal`. Every model (SQL, JSON, Graph, Vector) *must* recover through the exact same WAL replay path.
2. **One IR Boundary:** Frontends (`SQL`, `MQL`, `GQL`) must never touch storage directly; they only emit validated `strata-ir` trees.
3. **Sync Core, Async Edges:** Keep all `VectorBatch` execution math pure synchronous Rust over slices—easy to unit test, benchmark, and SIMD-vectorize without async lifetimes.
4. **No Unchecked `unsafe` Outside Three Crates:** Restrict `unsafe` (page pointer casting, SIMD intrinsics, `io_uring` FFI) strictly to `strata-io`, `strata-buf`, and `strata-types`—the rest of the database (`opt`, `exec`, `txn`, `frontends`) stays 100% safe Rust!
5. **Every Bug Must Reproduce as a Single `u64` DST Seed:** Never close a crash/concurrency bug until a failing `strata-sim` seed reproduces it deterministically in `<1 second`.

---

## Summary Comparison: StrataDB vs. Investigated Systems

| Capability | PostgreSQL | DuckDB | MySQL (InnoDB) | StrataDB (Proposed Rust Blueprint) |
|---|---|---|---|---|
| **Core Paradigm** | Multi-process ORDBMS | Embedded Vectorized OLAP | Two-layer OLTP Server | Microkernel + Composable Pipe Dataflow |
| **Workload Fit** | OLTP + Moderate OLAP | Pure OLAP (Single-node) | High-Concurrency Point OLTP | **True HTAP (OLTP + OLAP + Graph + Document)** |
| **Document / JSON** | `JSONB` + GIN (no columnar shredding) | `VARIANT` (2.0) | `JSON` (LOB/row overhead) | **Binary `Variant` + Auto PAX Shredding** |
| **Property Graph** | Emulated via SQL/Recursive CTEs | Emulated via SQL/DuckPGQ ext | Emulated via SQL | **Native L1 CSR Adjacency + WCOJ** |
| **MVCC & GC** | In-heap + `VACUUM` + 32-bit XID | Optimistic deltas (writer aborts) | In-place + Undo + Purge + Gap Locks | **64-bit Epoch + Hybrid Locks + EBR GC** |
| **WAL & Replication** | Single WAL (Physical + Logical) | Logical WAL (Single-node) | Split Redo + Binlog (2PC required) | **Single Unified WAL + Multi-Raft + CDC** |
| **Crash Isolation** | OS Process (`fork`) | Host process | Single `mysqld` process | **Safe Rust + WASM Extension Sandbox** |
| **Testability** | Unit/TAP/Isolation tests | SQLLogicTest (millions of queries) | MTR test suite | **Deterministic Simulation Testing (DST)** |
