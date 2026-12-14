# Review of the StrataDB Blueprint and a Revised Unified Architecture Proposal

**Date:** 2026-12-14
**Reviews:** [`rust_unified_database_architecture_blueprint.md`](./rust_unified_database_architecture_blueprint.md) ("StrataDB")
**Evidence base:** [PostgreSQL deep dive](../postgresql/postgresql_architecture_deep_dive.md), [DuckDB deep dive](../duckdb/duckdb_architecture_deep_dive.md), [MySQL deep dive](../mysql/mysql_architecture_deep_dive.md), [comparative analysis](../comparative/database_architecture_comparative_analysis.md), the three `docs/archives/*_notes.md` files, and general database-systems literature where the research docs are silent.

The original blueprint is left unchanged. This file records the review and proposes a revised approach ("StrataDB v2", working name) that keeps what the blueprint gets right and fixes what does not hold.

---

## 1. Verdict

**The direction is mostly right; the architecture as written is not correct.**

The blueprint draws the right lessons from the three engines on several points:

- One WAL instead of MySQL's `binlog` + `redo` with internal 2PC (MySQL deep dive §34–37).
- 64-bit commit timestamps instead of PostgreSQL's 32-bit `XID` and freezing (PostgreSQL deep dive §16, §34–37).
- Push-based vectorized pipelines with 2,048-row batches and selection vectors (DuckDB deep dive §12, §23).
- Compressed columnar row groups with zone maps for analytics (DuckDB deep dive §13–14).
- A unified memory budget with spill-to-disk (DuckDB deep dive §21–22).
- RAII page guards, typestate transactions, and deterministic simulation testing as Rust-specific reliability levers.
- Sandboxed extensions instead of in-process C shared libraries (PostgreSQL deep dive §32).

But several core mechanisms contradict each other or do not deliver what the text claims, and the scope and size estimates are far from realistic. Section 2 lists the problems; sections 3–8 propose a design that removes them.

---

## 2. Problems Found in the Blueprint

Severity: **High** = the design cannot work as described; **Medium** = works but misses a stated goal or claim; **Low** = factual slip.

| # | Severity | Blueprint section | Problem |
|---|---|---|---|
| 1 | High | §3 Approach E, §9.3 | **Thread-per-core ownership of hot L0 state conflicts with multi-row transactions, secondary indexes and snapshot scans.** If `core_id = hash(key) % cores`, a transaction that touches two keys on two cores needs cross-core coordination (an intra-node commit protocol), a secondary-index lookup must either scatter to every core or hit a global index that is no longer core-owned, and an OLAP scan must merge un-compacted L0 rows from every core into one consistent snapshot. The blueprint says L0 structures are `Rc` / `!Send` and core-local, so other cores cannot read them in safe Rust at all. None of these paths is designed. |
| 2 | High | §2 table, §10.1, §12 | **"Single sharded WAL" plus Multi-Raft is not one log.** A WAL sharded per core needs a global commit order (or a cross-shard commit record) for multi-shard transactions and a consistent cut at recovery. In distributed mode each Raft group has its own log, and cross-shard transactions use Percolator / parallel-commit 2PC. That is the same class of coordination the blueprint rejects in MySQL (`ordered_commit`). The goal should be "one log per replication unit, no second log inside a node", not "no 2PC anywhere". |
| 3 | High | §6.3 | **`VertexId = (RowGroupId << 20) \| Offset` is a physical address.** Rows in L0 have no row group yet, and every L0→L1 compaction or L1 merge moves rows, so every CSR edge pointing at a moved vertex must be rewritten. Identity must be logical and stable; location is a separate mapping. |
| 4 | High | §9.3, §4.3 | **Epoch-Based Reclamation is conflated with MVCC garbage collection.** EBR makes freeing memory safe for lock-free readers; it does not decide which versions are still visible. Version GC needs a snapshot watermark (oldest active read timestamp). Because version chains live only in memory, one long OLAP query (which HTAP explicitly targets) pins every newer version in RAM. That is InnoDB's History List Length problem (MySQL deep dive §17) moved into memory, with OOM instead of undo-tablespace growth. The blueprint rejects HLL stalls but has no answer for them. |
| 5 | High | §9.3 | **Wait-Die does not make conflicting writers "queue cleanly instead of aborting".** Under Wait-Die a younger transaction that requests a lock held by an older one is aborted. On a hot row, most requesters are younger, so Wait-Die aborts more than DuckDB-style first-writer-wins in some patterns. Queuing without aborts needs a lock queue plus deadlock detection (InnoDB, PostgreSQL) or deterministic ordering. |
| 6 | Medium | §9.1, §10.1 | **Torn-page defense does not fit 256 KiB–2 MiB pages.** Logging a full-page image of a 2 MiB columnar frame after every checkpoint multiplies WAL volume. The blueprint also lists both FPI and a doublewrite log, and both DuckDB-style copy-on-write dual headers and ARIES fuzzy checkpoints (§2 table vs §10.1) without choosing. Large immutable segments should never be updated in place, which removes the torn-page problem for them entirely. |
| 7 | Medium | §6.2, §8.1 | **MQL and Cypher do not "map 1:1" to relational algebra.** MongoDB distinguishes `null` from a missing field, matches a predicate against any element of an array, and orders values across BSON types. Cypher variable-length patterns (`*1..3`) have path and relationship-uniqueness semantics that are not joins. Each frontend needs its own semantic layer before the shared IR, or results will silently differ from the source system. |
| 8 | Medium | §6.4 | **Updating HNSW / DiskANN and BM25 indexes synchronously inside the OLTP commit** adds milliseconds to commit latency (HNSW inserts are expensive) and HNSW has no natural MVCC visibility. Exactness can be kept without that cost (section 5.6). |
| 9 | Medium | §6.3 | **"Index-free O(1) hops" ignores MVCC.** With an L0 edge delta tree, tombstones and snapshot visibility, each hop is a merge of the CSR slice with L0 deltas plus visibility checks. Still fast, but not O(1) and not free of index probes. |
| 10 | Medium | §5, §13 | **Size and schedule are not credible.** ~84k LOC and 12 months for three query languages, three wire protocols, DPHyp + WCOJ, a B-link tree, PAX with six encodings, JSON shredding, CSR, ART, HNSW, BM25, Multi-Raft, Percolator, WASM and a DST harness. For scale: DuckDB alone, which covers only one model on a single node, is several hundred thousand lines of C++ outside `third_party`. Per-crate figures (for example 5k LOC for MVCC, hybrid locking and deadlock handling) are far below comparable systems. The `<100k LOC` target is a wish, not something the research supports. |
| 11 | Medium | §11 | **Running OLAP and OLTP on the same cores** with cooperative yields every 2,048 rows bounds CPU time but not cache pollution, memory-bandwidth contention or TLB pressure, which are what drive OLTP p99 in HTAP systems. A 2,048-row batch of wide strings or `Variant` extraction can also run far longer than 50 µs. |
| 12 | Medium | §2 header, §1 | **Lineage is overstated.** Graph storage, WCOJ, Raft, Percolator, Umbra pages, WASM, DST, HNSW and JSON shredding do not appear in the three researched codebases (MySQL Group Replication is the only consensus system studied). These choices may be good, but they are not "verified in the PostgreSQL, DuckDB and MySQL source codebases" and need their own evidence. |
| 13 | Medium | §7.2 | **"<20 µs with zero heap allocations"** is stated as a result, not a design. It can hold for a cached point read; a write is bounded by group-commit `fdatasync` latency (tens to hundreds of µs on local NVMe, milliseconds on cloud block storage). |
| 14 | Low | §11 | `IOSQE_IO_LINK` orders linked submissions; it is not a priority mechanism. Priority in io_uring comes from the per-SQE `ioprio` field and, more practically, from separate rings and admission control in the engine. |
| 15 | Low | §9.1 | Umbra's page size classes start at 64 KiB and double from there; 4–16 KiB classes are a LeanStore-style choice, not Umbra-style. |

Minor slips in the per-database research docs, for completeness (outside the unified file):

- PostgreSQL deep dive §22: `io_method` accepts `sync`, `worker` and `io_uring`; direct I/O is a separate developer setting (`debug_io_direct`), not an `io_method` value.
- PostgreSQL archive notes and deep dive §13: `tuptoaster.c` was split into `heaptoast.c`, `detoast.c` and `toast_internals.c` in PostgreSQL 13.
- Release facts dated after mid-2026 (PostgreSQL 19, DuckDB 2.0 "Quack", MySQL 26.10) were not re-verified in this review.

---

## 3. Revised Design Thesis

> **Unify the kernel, not the engines.** Only four things must be single and shared: the transaction timestamp authority, the log, the catalog, and the snapshot contract. Everything else (layouts, indexes, executors, frontends) plugs into that narrow waist and can be added one at a time.

Design principles that follow:

1. **Shared-everything inside a node, shared-nothing between nodes.** Inside one machine, use latch-free / optimistic-latch data structures that any core can read and write (LeanStore- and Umbra-style optimistic lock coupling). Keep thread-per-core only at the network and I/O edge. This keeps multi-key transactions, global secondary indexes and consistent scans simple, and leaves partitioning to the distributed layer where it is unavoidable.
2. **Logical identity, physical location separately.** Every row gets a stable 64-bit `RowId` at insert. Layouts map `RowId` to location; nothing outside the storage layer stores physical addresses.
3. **Immutable large data, mutable small data.** Only the hot row store is updated in place on fixed-size pages. Columnar segments, CSR adjacency, and vector / text index segments are written once and replaced, never patched.
4. **Bounded version memory.** MVCC versions have a bounded in-memory footprint and an on-disk overflow, and long analytical reads use segment snapshots instead of pinning row versions.
5. **Reuse before rewrite.** Own the parts that are the product (transactional kernel, HTAP storage, OLTP fast path). Start the analytical query layer on an existing Rust engine and replace pieces only where measurements justify it.
6. **One model at a time, behind explicit exit criteria.** SQL first; documents and graphs arrive as layers on the same kernel, each with its own semantic tests.

---

## 4. Architecture Overview

```mermaid
flowchart TB
    subgraph Front ["Frontends (each with its own semantic layer)"]
        PG["SQL over PGWire"]
        PGQ["SQL/PGQ graph patterns (later: Cypher subset)"]
        DOC["Document API subset (later)"]
        EMB["Embedded Rust / Python / Arrow Flight SQL"]
    end

    Front --> PLAN["Logical plan (SQL algebra + Unnest + PathExpand)"]
    PLAN --> ROUTE{"Plan class"}
    ROUTE -->|"PK point read / write"| FAST["OLTP fast path (interpreted, no pipelines)"]
    ROUTE -->|"Scan / join / aggregate / traversal"| VEC["Vectorized push pipelines (Arrow batches)"]

    subgraph Kernel ["Transactional kernel (the narrow waist)"]
        TS["Timestamp oracle: 64-bit start_ts / commit_ts"]
        LOG["One log per node (group commit, parallel append)"]
        CAT["Catalog (versioned, in the log)"]
        SNAP["Snapshot contract: scan(table, snapshot) -> batches"]
        LOCK["Row locks: lock queue + deadlock detection"]
    end

    FAST --> Kernel
    VEC --> Kernel

    subgraph Store ["Storage layouts behind the snapshot contract"]
        ROW["Hot row store: PK B+tree, 16 KiB pages, in-place newest version"]
        VER["Version store: bounded in-memory chains + on-disk overflow"]
        COL["Immutable columnar segments + delete bitmaps (Variant shredding)"]
        IDX["Per-segment indexes: zone maps, ART / bloom, CSR adjacency, HNSW, BM25"]
    end

    Kernel <--> Store
    COL --> OBJ["Optional object-store tier"]
```

How a write flows: the fast path or a DML pipeline locks the row, writes the new version into the hot row store in place, pushes the old version to the version store, and appends one logical-redo record to the node log. Commit is one group-committed `fdatasync`.

How a scan flows: the scan asks each layout for batches visible at its snapshot. Columnar segments return Arrow batches filtered by their delete bitmap and `commit_ts` range; the hot row store returns rows newer than the last seal. The executor never knows which layout a row came from.

---

## 5. Key Decisions

### 5.1 Threading and scheduling

- **Within a node:** a shared buffer manager and B+tree with optimistic lock coupling (version-validated reads, exclusive latches only for writes and splits). Any core can serve any transaction. This is the model InnoDB and PostgreSQL already prove at 64–128 cores (MySQL deep dive §25, PostgreSQL deep dive §25), minus their global-mutex history.
- **Edges:** one `io_uring` ring per core for network and disk I/O.
- **Workload isolation:** separate **core pools** for OLTP and analytics (configurable split, for example 50/50, adjustable at runtime), separate memory pools, and token-bucket I/O limits for analytics and background work. Analytics never runs on an OLTP core. This trades some peak utilization for predictable OLTP tail latency, which is the stated goal.
- **Analytics:** morsel-driven work stealing inside the analytics pool, as in DuckDB (DuckDB deep dive §23).

### 5.2 Transactions and concurrency control

- **Timestamps:** 64-bit `start_ts` and `commit_ts` from a node-local oracle (hybrid logical clock in distributed mode). No wraparound, no freezing.
- **Default isolation:** Snapshot Isolation. Write-write conflicts on a row are resolved by **waiting on a per-row lock queue** with **wait-for-graph deadlock detection** (as InnoDB and PostgreSQL do), not Wait-Die. Optional `NOWAIT` / lock timeout per transaction.
- **Serializable:** Serializable Snapshot Isolation in the PostgreSQL style (`predicate.c`, PostgreSQL deep dive §18) as a later milestone, not day one.
- **Rationale:** this gives the "conflicting OLTP writers queue instead of aborting" behavior the blueprint wanted, which Wait-Die does not.

### 5.3 Version storage and garbage collection

- **Newest-version-in-place** in the hot row store (avoids PostgreSQL's full-row copies and index write amplification on non-indexed updates; PostgreSQL deep dive §34–37). Old versions go to a **version store**: per-row delta chains in memory with a fixed memory budget, overflowing to an on-disk append-only version log when the budget is reached.
- **GC watermark:** versions older than the oldest active `start_ts` are reclaimed; the watermark is tracked explicitly. EBR is used only to free memory safely under lock-free readers.
- **Long analytical reads do not pin row versions.** An analytical query reads (a) sealed columnar segments, which are immutable and carry `commit_ts` ranges, plus (b) the hot row store at its snapshot. When the version store passes its budget, queries older than a configurable age are switched to (or required to use) the **last sealed snapshot**, or are cancelled with a clear error. This turns InnoDB's unbounded HLL growth into an explicit, observable policy.

### 5.4 Storage layouts and identity

- **`RowId`:** 64-bit, assigned at insert, never reused, never changes. Primary-key B+tree leaves store the newest version and the `RowId`. Secondary indexes on the hot store map `key -> (PK)`, accepting InnoDB's double lookup for non-covering reads (MySQL deep dive §15) because it keeps secondary indexes stable under in-place updates and compaction.
- **Hot row store:** fixed 16 KiB pages, CRC32C checksums, torn-page protection by **full-page images in the log** after each checkpoint (one mechanism, not two). Pages are small, so FPI volume stays bounded.
- **Columnar segments:** immutable files of ~122,880-row groups with 2,048-row vectors, zone maps, and lightweight encodings (bitpacking, RLE, dictionary, FSST, ALP), as in DuckDB (DuckDB deep dive §14). Segments are sorted or clustered by `RowId`. Updates and deletes against sealed data are recorded as **delete bitmaps** plus a new version in the hot store; merges rewrite segments copy-on-write and switch them in with one log record. No in-place writes, so no FPI or doublewrite for large data.
- **Semi-structured data:** a binary `Variant` column type. At seal time, frequent paths with stable types are shredded into typed sub-columns, following the **Apache Parquet Variant shredding layout** so segments stay readable by other tools. Shredding decisions are per segment; the reader handles mixed segments.
- **Graph adjacency:** not a separate storage layer. Edges are rows in an edge table (`src RowId`, `dst RowId`, label, properties). For each sealed edge segment, a **CSR adjacency index** is built over `src` (and one over `dst`), storing `RowId`s with a per-segment dense remap. A traversal merges CSR slices with recent edges from the hot store and filters by snapshot and delete bitmaps. This is the approach of systems that add graph queries to columnar relational storage (for example DuckPGQ and Kùzu), and it reuses every kernel guarantee.
- **Vector and full-text indexes:** built **per sealed segment** (Lucene-style), asynchronously, never inside the commit path. A query searches all segment indexes and does an **exact brute-force scan over the small unsealed hot tail**, then merges. Results stay transactionally exact at the snapshot without slowing commits.

### 5.5 Log, checkpoint and recovery

- **One log per node**, appended in parallel through reserved LSN ranges (the technique MySQL 8.0 used to remove `log_sys->mutex`; MySQL deep dive §24) and group-committed.
- **Records:** logical redo for row operations, structural records for page splits and segment switch-ins, FPIs for hot pages. **No undo in the log** if the hot store uses a no-steal policy for uncommitted data (uncommitted versions live in the version store, which is volatile); recovery is redo-only, like PostgreSQL (PostgreSQL deep dive §20).
- **Checkpoints:** fuzzy checkpoints of the hot store plus a manifest of live segments. Recovery = load manifest, replay log from the checkpoint LSN.
- **CDC and replication** read the same log. In distributed mode the **Raft log of each range is that range's log**; a node does not keep a second log. Cross-range transactions use a commit protocol over Raft groups and the document says so plainly.

### 5.6 Query layer

- **Phase 1 reuses Apache DataFusion** (Arrow-native, vectorized, extensible Rust query engine) for parsing, planning and analytical execution, with a custom table provider that implements the snapshot contract. This removes tens of thousands of lines from the first milestones.
- **Known gaps to own later, only if measured:** DataFusion's join-order search is simpler than DPHyp (DuckDB and MySQL hypergraph optimizer; DuckDB deep dive §11, MySQL deep dive §11), and its execution is pull-based async streams rather than DuckDB-style push pipelines. Replace the join orderer first; replace execution only if profiles show scheduler overhead dominating.
- **OLTP fast path:** owned code. A plan classifier sends PK point reads, point updates and small inserts to an interpreted executor that works directly on the B+tree with prepared-statement caching and no batch allocation.
- **Frontends:** SQL over PGWire first. Graph queries arrive as **SQL/PGQ** (`GRAPH_TABLE ... MATCH`, SQL:2023), which is closer to the SQL algebra than Cypher and keeps one dialect; a Cypher subset can lower to the same operators later. A document API comes last, as a documented subset with its own semantic test suite for null / missing, array matching and type ordering.

### 5.7 Extensions

- Internal modules: static Rust traits.
- User functions, triggers and validators: WebAssembly components (`wasmtime`) with memory and fuel limits, called in batches (one call per vector, not per row) to keep the boundary cost small.

### 5.8 Reliability engineering

Keep the blueprint's strongest idea and make it concrete:

- **Deterministic simulation testing from the first commit:** all time, randomness, disk and network go through an injected environment; a single seed reproduces any failure. Fault injection covers torn writes, lost unsynced writes, bit flips, crashes mid-merge and mid-checkpoint.
- **Differential SQL testing:** run the sqllogictest corpora (SQLite's and DuckDB's) and compare results against PostgreSQL for the supported dialect.
- **Model checking of the commit and recovery protocols** (for example a TLA+ or Stateright model) before distributed mode.
- `unsafe` confined to the I/O, buffer and vector-kernel crates, as the blueprint proposes.

---

## 6. Decision Comparison: Blueprint vs. Revised

| Area | Blueprint (StrataDB) | Revised proposal | Why |
|---|---|---|---|
| Intra-node concurrency | Thread-per-core shard owns hot keys | Shared-everything, optimistic latching; thread-per-core only for I/O | Multi-key txns, global secondary indexes and consistent scans (problem 1) |
| Workload isolation | Same cores, cooperative yields | Separate core, memory and I/O pools | Cache and bandwidth interference (problem 11) |
| Write conflicts | Wait-Die | Lock queue + deadlock detection, SI default, SSI later | Wait-Die aborts the waiters it claims to queue (problem 5) |
| Version GC | EBR on in-memory chains | Explicit watermark, bounded version store with disk overflow, sealed-snapshot fallback | Long OLAP reads (problem 4) |
| Row identity | `(RowGroupId, Offset)` | Stable logical `RowId` | Compaction moves rows (problem 3) |
| Large data writes | Variable pages up to 2 MiB, FPI or doublewrite | Immutable segments, copy-on-write switch-in | Torn pages and WAL volume (problem 6) |
| Graph | Separate CSR storage layer | CSR as per-segment index over edge tables, SQL/PGQ first | Reuses kernel guarantees (problems 9, 12) |
| Vector / text | Synchronous in commit | Per-segment async indexes + exact scan of hot tail | Commit latency (problem 8) |
| Log | "Single sharded WAL" + Multi-Raft | One log per node; Raft log = log per range; 2PC across ranges stated | Honest coordination model (problem 2) |
| Query layer | Custom IR, optimizer, executor | DataFusion first, own the join orderer and fast path | Size and schedule (problem 10) |
| Frontends | SQL + MQL + Cypher at once, "1:1" | SQL, then SQL/PGQ, then document subset, each with semantic tests | Semantics differ (problem 7) |

---

## 7. Roadmap with Exit Criteria

Effort figures are rough planning ranges for a small team, not commitments.

| Phase | Scope | Exit criteria |
|---|---|---|
| **0. Kernel + simulation** | Environment abstraction, log with group commit, hot-row B+tree with OLC, timestamps, lock manager, version store, recovery, DST harness | Zero lost committed writes across 100k+ simulated crash cycles; YCSB A/B/C single-node baseline recorded |
| **1. SQL OLTP** | PGWire, DataFusion integration, fast path, catalog, secondary indexes | Passes the chosen sqllogictest subset; TPC-C runs with SI; p99 targets defined from measurements, not assumed |
| **2. HTAP storage** | Seal / merge to columnar segments, delete bitmaps, zone maps, core pools | TPC-H / ClickBench within an agreed factor of DuckDB on the same hardware; **CH-benCHmark** shows OLTP p99 regression under concurrent analytics below an agreed bound |
| **3. Semi-structured** | `Variant` type, Parquet-compatible shredding, path pushdown | JSON path queries on shredded data reach typed-column scan speed on benchmark datasets |
| **4. Graph** | Edge tables, per-segment CSR, `PathExpand`, SQL/PGQ, WCOJ for cyclic patterns | LDBC SNB Interactive / BI subset runs correctly; multi-hop latency measured against a SQL-join baseline |
| **5. Search** | Per-segment HNSW and BM25, hot-tail exact scan | Recall and latency targets on standard ANN and text benchmarks; commit latency unchanged |
| **6. Distributed** | Range partitioning, Raft per range, cross-range commit, object-store tier | Jepsen-style tests pass for SI; model-checked commit protocol |
| **7. Document API** | Document subset with semantic test suite | Documented compatibility matrix; differential tests against the reference system for the supported subset |

Size expectation: phases 0–2 are a substantial single-node HTAP engine (own code likely in the 60k–120k line range on top of DataFusion and Arrow); the full scope through phase 7 is several times that. Keeping the kernel narrow is what keeps each later phase additive instead of a rewrite.

---

## 8. Open Questions to Settle Before Phase 0

1. **Target deployment first:** embedded library, single-node server, or both? This decides whether core pools and PGWire belong in phase 1.
2. **Hot-store size limit:** should the hot row store be required to fit in memory (simpler, Hekaton / HyPer style) or be fully paged (LeanStore / Umbra style)? The proposal assumes paged.
3. **Seal policy:** time-based, size-based, or access-temperature-based sealing, and how fresh analytical reads must be by default.
4. **Default isolation for analytics:** exact snapshot (may pin versions) vs. last sealed snapshot (bounded memory, slightly stale). The proposal makes this a per-session setting with a safe default.
5. **DataFusion fit:** benchmark the push vs. pull overhead and the join-order quality on TPC-H / JOB before committing to keep or replace each part.
6. **Licensing and compatibility scope** for any non-SQL wire protocols.
