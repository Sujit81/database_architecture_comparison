# Review of the StrataDB Blueprint and a Revised Unified Architecture Proposal

**Date:** 2026-12-14 (revision 2: evidence pass against published systems and papers, same day)
**Reviews:** [`rust_unified_database_architecture_blueprint.md`](./rust_unified_database_architecture_blueprint.md) ("StrataDB")
**Evidence base:** [PostgreSQL deep dive](../postgresql/postgresql_architecture_deep_dive.md), [DuckDB deep dive](../duckdb/duckdb_architecture_deep_dive.md), [MySQL deep dive](../mysql/mysql_architecture_deep_dive.md), [comparative analysis](../comparative/database_architecture_comparative_analysis.md), the three `docs/archives/*_notes.md` files, and (new in revision 2) published papers, documentation and engineering write-ups from systems that faced the same problems. Every external source is listed in [section 12](#12-sources) with a link.

The original blueprint is left unchanged. This file records the review and proposes a revised approach ("StrataDB v2", working name) that keeps what the blueprint gets right and fixes what does not hold.

**How to read revision 2.** Section 3 checks each problem from the first review against how real systems handled it and gives a verdict: **Confirmed**, **Refined** (right problem, better fix found) or **Corrected** (the first review overstated it or got the fix wrong). Section 4 lists every correction to the first review. Sections 5–10 are the revised design, updated where the evidence pointed elsewhere. Section 13 is the change log.

---

## 1. Verdict

**The direction is mostly right; the architecture as written is not correct.** The evidence pass keeps this verdict, but it also shows that two of the first review's objections were too strong and that part of the first revised design was itself wrong.

The blueprint draws the right lessons from the three engines on several points:

- One WAL instead of MySQL's `binlog` + `redo` with internal 2PC (MySQL deep dive §34–37).
- 64-bit commit timestamps instead of PostgreSQL's 32-bit `XID` and freezing (PostgreSQL deep dive §16, §34–37).
- Push-based vectorized pipelines with 2,048-row batches and selection vectors (DuckDB deep dive §12, §23).
- Compressed columnar row groups with zone maps for analytics (DuckDB deep dive §13–14).
- A unified memory budget with spill-to-disk (DuckDB deep dive §21–22).
- RAII page guards, typestate transactions, and deterministic simulation testing as Rust-specific reliability levers.
- Sandboxed extensions instead of in-process C shared libraries (PostgreSQL deep dive §32).

Evidence summary for the 15 problems (section 3): **10 confirmed**, **2 refined**, **3 corrected**.

- **Still blocking:** thread-per-core data ownership for a general multi-model SQL engine (problem 1), physical vertex IDs under compaction (3), and long analytical reads pinning in-memory versions (4). Published systems either avoid these designs or added substantial machinery to survive them.
- **Weaker than first stated:** a per-core ("sharded") WAL is a proven technique when it carries a cross-log ordering scheme (problem 2, now Medium). Wait-Die is one of the more scalable locking schemes on many cores; its cost is aborts, not correctness (problem 5, now Medium). Synchronous vector index maintenance is what pgvector does today; it is a cost trade-off, not a design error (problem 8).
- **Wrong in the first revised design:** "one log per node, redo-only, no-steal" does not fit a paged hot store that updates the newest version in place. Section 7.5 now uses per-worker logs with before-images, as LeanStore does.

---

## 2. Problems Found in the Blueprint

Severity: **High** = the design cannot work as described; **Medium** = works but misses a stated goal or claim; **Low** = factual slip. Severity and wording reflect revision 2; the "Evidence" column points to section 3.

| # | Severity | Blueprint section | Problem | Evidence |
|---|---|---|---|---|
| 1 | High | §3 Approach E, §9.3 | **Thread-per-core ownership of hot L0 state conflicts with multi-row transactions, secondary indexes and snapshot scans.** If `core_id = hash(key) % cores`, a transaction that touches keys on two cores needs an intra-node commit protocol, a secondary-index lookup must scatter or hit a global index that is no longer core-owned, and an OLAP scan must merge L0 rows from every core into one snapshot. L0 structures are `Rc` / `!Send`, so other cores cannot read them in safe Rust. None of these paths is designed. | Confirmed (3.1) |
| 2 | Medium (was High) | §2 table, §10.1, §12 | **The "single sharded WAL" is missing its ordering and commit rules, and Multi-Raft is not one log.** Per-core logs are a proven technique, but only with a cross-log ordering scheme (epochs or global sequence numbers) and a rule for when a commit must wait for other logs; the blueprint specifies neither. In distributed mode each Raft group has its own log and cross-range transactions need a commit protocol, so "no 2PC anywhere" cannot hold; the honest goal is "no second log inside a node, one cheap commit protocol across ranges". | Corrected (3.2) |
| 3 | High | §6.3 | **`VertexId = (RowGroupId << 20) \| Offset` is a physical address** stored in persistent CSR. Rows in L0 have no row group yet, and every compaction moves rows, so every edge pointing at a moved vertex must be rewritten. Identity must be logical and stable; location is a separate mapping. | Confirmed (3.3) |
| 4 | High | §9.3, §4.3 | **Epoch-Based Reclamation is conflated with MVCC garbage collection,** and one long OLAP query pins every newer in-memory version. EBR makes freeing memory safe; it does not decide visibility. Without explicit watermarks and pruning, HTAP turns InnoDB's History List Length problem (MySQL deep dive §17) into an out-of-memory problem. | Confirmed, fix refined (3.4) |
| 5 | Medium (was High) | §9.3 | **Wait-Die does not make conflicting writers "queue cleanly instead of aborting".** A younger requester of a lock held by an older transaction is aborted, so hot rows produce aborts. Wait-Die itself is a sound, scalable choice for short transactions; the error is the claim about queuing, and the missing policy for long or interactive transactions where a restart is expensive. | Corrected (3.5) |
| 6 | Medium | §9.1, §10.1 | **Torn-page defense does not fit 256 KiB–2 MiB pages,** and the blueprint lists both FPI and a doublewrite log, and both copy-on-write dual headers and ARIES fuzzy checkpoints, without choosing. Large immutable segments should never be updated in place. | Confirmed (3.6) |
| 7 | Medium | §6.2, §8.1 | **MQL and Cypher do not "map 1:1" to relational algebra** (null vs missing, any-element array matching, cross-type ordering, variable-length path semantics). Each frontend needs its own semantic layer before the shared IR. | Confirmed in part (3.7) |
| 8 | Medium | §6.4 | **Maintaining HNSW / DiskANN and BM25 synchronously in the OLTP commit** slows inserts and makes filtered vector search return fewer rows than asked, but it works (pgvector does it). The blueprint should state the cost and offer an asynchronous per-segment option. | Corrected (3.8) |
| 9 | Medium | §6.3 | **"Index-free O(1) hops" ignores MVCC and CSR update cost.** Each hop merges a CSR slice with recent edge changes plus visibility checks; a mutable CSR is expensive to update. | Confirmed (3.9) |
| 10 | Medium | §5, §13 | **Size and schedule are not credible** (~84k LOC in 12 months for three languages, three protocols, two optimizers, five index families, Multi-Raft, Percolator, WASM and DST). DuckDB's `src/` alone is about 778k lines of C++ at the researched commit. | Confirmed, now measured (3.10) |
| 11 | Medium | §11 | **Running OLAP and OLTP on the same cores** with cooperative yields bounds CPU time but not cache, memory-bandwidth or TLB interference, which drive OLTP tail latency in HTAP systems. | Confirmed (3.11) |
| 12 | Medium | §2 header, §1 | **Lineage is overstated.** Graph storage, WCOJ, Raft, Percolator, Umbra pages, WASM, DST, HNSW and JSON shredding do not appear in the three researched codebases; they need their own evidence (section 3 now supplies some). | Confirmed (3.12) |
| 13 | Medium | §7.2 | **"<20 µs with zero heap allocations"** is stated as a result. It can hold for a cached point read; a durable write is bounded by log flush latency. | Confirmed (3.13) |
| 14 | Low | §11 | `IOSQE_IO_LINK` orders linked submissions; it is not a priority mechanism. | Confirmed (3.14) |
| 15 | Low | §9.1 | Umbra's page size classes start at 64 KiB and double; 4–16 KiB classes are not "Umbra-style". | Confirmed (3.15) |

Minor slips in the per-database research docs (outside the unified file):

- PostgreSQL deep dive §22: `io_method` accepts `sync`, `worker` (the default) and `io_uring`, and was added in PostgreSQL 18 ([postgresqlco.nf](https://postgresqlco.nf/doc/en/param/io_method/)). Direct I/O is a separate developer setting (`debug_io_direct`), not an `io_method` value. PostgreSQL 19 also replaced `io_workers` with `io_min_workers` / `io_max_workers` and automatic scaling ([PG 19 release notes](https://www.postgresql.org/docs/19/release-19.html)); worth adding if the deep dive is updated.
- PostgreSQL archive notes and deep dive §13: `tuptoaster.c` was split into `heaptoast.c`, `detoast.c` and `toast_internals.c` in PostgreSQL 13 (from the source history; not re-checked online in this pass).
- DuckDB docs describe `Quack` as "multi-process concurrent writes". The 2.0.0 announcement describes it as a protocol, served by the `quack` extension, that lets any DuckDB process serve its databases to clients (server mode), with `CONNECT` to attach to it. The multi-writer wording goes further than the announcement does. See section 11.

---

## 3. Evidence Check per Problem

### 3.1 Thread-per-core data ownership (problem 1): Confirmed

**What real systems show.**

- **ScyllaDB** runs shard-per-core with explicit message passing; when a request reaches a core that does not own the data, that core must forward it to the owner, and "any sharing of resources across cores must be explicitly handled" ([ScyllaDB](https://www.scylladb.com/product/technology/shard-per-core-architecture/)). This works because its unit of work is one partition key.
- **Redpanda** pins one thread per core and uses structured message passing between them; every topic partition is its own Raft group with its own log ([Redpanda architecture](https://docs.redpanda.com/24.3/get-started/architecture)). Again, the unit of work is one partition.
- **Partitioned OLTP (H-Store) on many cores:** Yu et al. found that H-Store "does not work well when the workload contains multi-partition transactions because of its coarse-grained locking scheme"; throughput fell as the multi-partition share grew and did not scale when transactions touched four or more partitions ([Staring into the Abyss, VLDB 2014](https://people.csail.mit.edu/devadas/pubs/1000cores.pdf)).
- **Shared-everything with optimistic latching scales:** LeanStore runs one worker per hardware thread, any worker serves any data, and B-trees use optimistic lock coupling; the authors state that partitioning "makes cross-partition operations expensive" and that optimistic locks let lock-based structures "scale just as well as lock-free data structures" ([LeanStore, VLDB 2024](https://vldb.org/pvldb/vol17/p4536-leis.pdf)).

**Conclusion.** Thread-per-core data ownership is proven for key-value stores and logs, where nearly every request touches one partition. A multi-model SQL engine with secondary indexes, joins, graph traversals and snapshot scans is the multi-partition case where the evidence shows it breaking down. The first review's fix (shared-everything inside a node, thread-per-core only for I/O, partitioning only across nodes) matches the LeanStore model and stands.

### 3.2 Sharded WAL and Multi-Raft (problem 2): Corrected

**What real systems show.**

- **Per-core logs scale better than one central log.** SiloR assigns disjoint groups of workers to separate loggers, writes value logs in parallel and orders them with 40 ms epochs; it reached 8.76 M txn/s on YCSB against 10.83 M without persistence, and recovered a 43 GB database in 106 s ([SiloR, OSDI 2014](https://www.read.seas.harvard.edu/~kohler/pubs/zheng14fast.pdf)).
- Haubenschild et al. give each worker thread its own WAL, order dependent records across logs with **global sequence numbers (GSN)** stored on pages, and use **Remote Flush Avoidance** so a commit usually flushes only its own log. They report about 857k TPC-C txn/s with 40 threads, against roughly 123k for their centralized-log ARIES variant, and state that "ARIES-style logging is limited by the global log" ([Rethinking Logging, SIGMOD 2020](https://db.in.tum.de/~leis/papers/rethinkingLogging.pdf)). These are the authors' own measurements on their hardware.
- **Cross-range commits are unavoidable but can be cheap.** CockroachDB's earlier protocol was a 2PC variant; Parallel Commits writes a `STAGING` transaction record in parallel with the writes and commits in one consensus round trip ([CockroachDB](https://www.cockroachlabs.com/blog/parallel-commits/)). TiKV uses Percolator-style 2PC across Raft groups.
- **One Raft log per range is standard.** TiKV moved Raft logs out of RocksDB into a dedicated append-only Raft Engine and reports 25–40% lower write I/O and up to 4% higher TPC-C throughput ([InfoQ on TiKV Raft Engine](https://www.infoq.com/articles/raft-engine-tikv-database)).

**Correction.** The first review called the sharded WAL a High-severity error and recommended a single node log. The evidence says the opposite on the single-node part: partitioned logs are the faster design, provided they carry an ordering scheme (SiloR epochs or GSN) and a commit flush rule (RFA). The blueprint's real gap is that it specifies neither, plus the "no 2PC" claim for distributed mode. Severity lowered to Medium; section 7.5 now adopts per-worker logs.

### 3.3 Physical vertex IDs (problem 3): Confirmed

**What real systems show.**

- Wu et al. measured logical vs physical version pointers in secondary indexes: logical pointers "always achieve a higher throughput especially when processing update-intensive workloads", because physical pointers force an insert into every secondary index for every new version ([Wu et al., VLDB 2017](https://www.vldb.org/pvldb/vol10/p781-Wu.pdf)). A persistent CSR holding physical row addresses is the same problem: every move rewrites every incoming edge.
- **DuckPGQ** does use DuckDB row IDs as dense vertex IDs, but it builds the CSR on the fly for each path query and throws it away, so row movement never invalidates it ([DuckPGQ, VLDB 2023](https://www.vldb.org/pvldb/vol16/p4034-wolde.pdf)).

**Conclusion.** Physical IDs are fine for an ephemeral, per-query CSR and wrong for a persistent one that outlives compaction. The fix (stable logical `RowId`, per-segment dense remap inside each CSR) stands.

### 3.4 Version GC and long analytical reads (problem 4): Confirmed, fix refined

**What real systems show.**

- **The failure is real and common.** Alhomssi and Leis show TPC-C throughput collapsing once a long-running OLAP query starts in WiredTiger, PostgreSQL and baseline LeanStore ([Scalable and Robust SI, VLDB 2023](https://www.vldb.org/pvldb/vol16/p1426-alhomssi.pdf), figure 1). TiDB's GC never advances past the `start_ts` of a running transaction, so long transactions keep old versions alive (default GC life time 10 minutes) ([TiDB GC](https://docs.pingcap.com/tidb/dev/garbage-collection-overview/)).
- **Bounded versions with eager pruning.** Freitag et al. prune versions while traversing chains, so the number of versions per object is bounded by the number of active transactions; versions stay in memory and are never persisted; and a transaction that would exhaust version memory is aborted. TPC-C version memory stays roughly constant ([Freitag et al., VLDB 2022](https://www.vldb.org/pvldb/vol15/p2797-freitag.pdf)).
- **Separate OLTP and OLAP watermarks.** LeanStore tracks the oldest OLTP and the newest OLAP transaction separately and prunes the "dead zone" between them; tombstones needed only by OLAP move to a per-index **Graveyard Index** that OLTP never reads. The authors report that "only by using the Graveyard Index" OLTP throughput stays stable, at about 2 M TPC-C txn/s on 64 cores with a concurrent scan ([Alhomssi and Leis](https://www.vldb.org/pvldb/vol16/p1426-alhomssi.pdf)).
- **Transaction-level GC is the cheapest.** Wu et al. found that transaction-level GC "provided the best performance with the smallest memory footprint" ([Wu et al.](https://www.vldb.org/pvldb/vol10/p781-Wu.pdf)). HyPer collects garbage continuously at commit ([HyPer MVCC](https://db.in.tum.de/~muehlbau/papers/mvcc.pdf)).

**Refinement.** The first revised design proposed a bounded in-memory version store that overflows to disk. The published fixes are better and avoid disk I/O on the version path: eager pruning so chains stay short, separate OLTP and OLAP watermarks with dead-zone pruning, a graveyard for OLAP-only tombstones, and, as a last resort, cancelling the transaction that would exceed the version budget. Long OLAP reads can still use sealed columnar snapshots (SingleStore and TiDB both serve analytics from immutable segments). Section 7.3 is updated.

### 3.5 Wait-Die (problem 5): Corrected

**What real systems show.**

- Yu et al. found that at medium contention **NO_WAIT and WAIT_DIE were the only 2PL variants that kept scaling past 512 cores**, while deadlock detection (DL_DETECT) thrashed at about 256 cores; NO_WAIT scaled best because it "eliminates this waiting". Both had high abort rates, which the authors call tolerable only because restarts were cheap in their tests ([Staring into the Abyss](https://people.csail.mit.edu/devadas/pubs/1000cores.pdf)).
- InnoDB uses a wait-for graph and rolls back the smallest transaction, but its documentation warns that "on high concurrency systems, deadlock detection can cause a slowdown when numerous threads wait for the same lock" and suggests disabling it in favor of a lock-wait timeout; a wait-for list over 200 transactions is treated as a deadlock ([MySQL 9.7 manual](https://dev.mysql.com/doc/refman/9.7/en/innodb-deadlock-detection.html)).
- PostgreSQL avoids the cost by checking for deadlocks only after a waiter has waited `deadlock_timeout` (default 1 s), on the assumption that deadlocks are rare ([PostgreSQL 19 docs](https://www.postgresql.org/docs/19/runtime-config-locks.html)).

**Correction.** The first review rated Wait-Die High and replaced it with a lock queue plus wait-for-graph detection. The evidence shows that eager deadlock detection is the scheme that thrashes on many cores, and that Wait-Die / No-Wait scale well when aborts are cheap. The blueprint's real errors are narrower: the claim that Wait-Die queues writers instead of aborting them, and no policy for long or interactive transactions, where a restart is expensive. Severity lowered to Medium; section 7.2 now uses a hybrid.

### 3.6 Torn pages on large pages (problem 6): Confirmed

- Umbra's smallest page class is 64 KiB and classes double from there ([Umbra, CIDR 2020](https://mail.vldb.org/cidrdb/papers/2020/p29-neumann-cidr20.pdf)), so full-page images for large classes are large.
- SingleStore keeps recent writes in an in-memory rowstore and flushes them to **immutable** columnstore segments, recording deletes as a bit vector in segment metadata ([SingleStore, SIGMOD 2022](https://images.go.singlestore.com/Web/MemSQL/%7Bd1e77ba1-0e3e-4194-8438-2e289cb2b87c%7D_research-paper-cloud-native-transactions-and-analytics-in-singlestore.pdf)). TiDB's TiFlash uses a delta + stable layout ([TiDB, VLDB 2020](https://www.cs.purdue.edu/homes/csjgwang/CloudNativeDB/TiDBVLDB20.pdf)). Neither updates large columnar blocks in place.

The fix (small fixed pages with FPI for the hot store only, immutable segments with copy-on-write switch-in for everything large) matches both systems and stands.

### 3.7 Query-language semantics (problem 7): Confirmed in part

- The Parquet Variant shredding spec has to encode "missing" (both `value` and `typed_value` null) separately from a present JSON `null` (a Variant null in `value`), and arrays cannot have missing elements ([Parquet Variant shredding](https://parquet.apache.org/docs/file-format/types/variantshredding/)). Any storage format for documents needs that three-way distinction, which a plain SQL `NULL` does not carry.
- Kùzu and DuckPGQ both implement graph queries with dedicated operators (adjacency-list joins, path operators, worst-case-optimal joins), not by lowering patterns to ordinary joins ([Kùzu, CIDR 2023](https://cs.uwaterloo.ca/~ssalihog/papers/kuzu-tr.pdf), [DuckPGQ](https://www.vldb.org/pvldb/vol16/p4034-wolde.pdf)).
- MongoDB's exact array and type-ordering rules were not re-checked online in this pass; the point rests on the general semantics described in section 2.

### 3.8 Synchronous vector and text indexes (problem 8): Corrected

**What real systems show.**

- **pgvector maintains HNSW synchronously** inside PostgreSQL transactions. Its README says HNSW "has slower build times and uses more memory" than IVFFlat, that higher `ef_construction` costs "index build time / insert speed", and that filtering is applied *after* the index scan, so a query can return fewer rows than asked "due to dead tuples or filtering conditions" ([pgvector README](https://github.com/pgvector/pgvector)). Building an HNSW index on millions of rows can take hours without parallel builds ([Neon](https://neon.com/blog/pgvector-30x-faster-index-build-for-your-vector-embeddings)).
- **LanceDB indexes asynchronously** and combines index results with an exhaustive search over new, unindexed rows; its documentation notes that query latency grows as unindexed data grows, and `optimize()` merges new data into the index incrementally ([LanceDB reindexing](https://docs.lancedb.com/indexing/reindexing)).

**Correction.** The first review said synchronous maintenance "adds milliseconds to commit latency" and has "no natural MVCC visibility". pgvector shows it is workable: visibility is checked on the heap after the index scan, at the price of slower inserts and short results under filters. The accurate statement is that both designs cost something: synchronous costs insert latency; asynchronous costs a brute-force scan over the unindexed tail, which must be kept small. The revised design keeps per-segment async indexes but now bounds the tail and offers synchronous maintenance as a per-index option (section 7.4).

### 3.9 Graph hops and CSR (problem 9): Confirmed

- Kùzu stores adjacency as double-indexed CSR used as join indices and states that CSR "has storage and update costs"; it is "transactional but read-optimized" with a single writer transaction ([Kùzu](https://cs.uwaterloo.ca/~ssalihog/papers/kuzu-tr.pdf)).
- DuckPGQ avoids CSR maintenance entirely by building it per query ([DuckPGQ](https://www.vldb.org/pvldb/vol16/p4034-wolde.pdf)).

Neither treats an MVCC-visible, concurrently updated CSR as free. The revised design (CSR only over sealed, immutable edge segments, merged with recent edges from the hot store) sits between the two and stands.

### 3.10 Size and schedule (problem 10): Confirmed, now measured

A sparse checkout of DuckDB at the commit the research used (`d9a13d1`) has about **778k lines** of `.cpp`/`.hpp` under `src/` and about 206k under `extension/` (raw line counts, including comments and blank lines; `third_party/` excluded). DuckDB covers one data model on one node, reuses no external query engine, and has been developed by a dedicated team since 2018. The blueprint's ~84k LOC for a multi-model, distributed system remains far outside that range. The first review's estimate for the revised phases 0–2 (60k–120k own lines on top of DataFusion) assumes heavy reuse and should be read as a lower bound.

### 3.11 OLTP and OLAP on the same cores (problem 11): Confirmed

- The TiDB paper reports that in CH-benCHmark, with analytics on TiFlash (separate nodes fed by asynchronous Raft learners), adding analytical clients reduced transactional throughput by at most 10%, while in MemSQL it fell by more than five times; the paper also cites drops of at least 3× for SAP HANA and at least 5× for HyPer under co-run analytics ([TiDB, VLDB 2020](https://www.cs.purdue.edu/homes/csjgwang/CloudNativeDB/TiDBVLDB20.pdf)). These are TiDB's own measurements and citations.
- Alhomssi and Leis show that even on shared cores, the bigger danger is version and tombstone build-up, not CPU time (section 3.4).

Physical separation of resources is the proven way to protect OLTP tail latency; the revised design's separate core, memory and I/O pools are the single-node version of TiDB's separate nodes.

### 3.12 Lineage (problem 12): Confirmed

Section 3 now gives external evidence for most of the borrowed ideas. Some of it supports the blueprint (WCOJ in Kùzu, Percolator / parallel commits, per-core logs), and some contradicts it (thread-per-core data ownership, physical IDs, Wait-Die "queuing"). The point stands: the blueprint should cite these systems, not the three researched codebases, for these ideas.

### 3.13 Latency claim (problem 13): Confirmed

No new external evidence was needed. A durable commit waits for a log flush; SiloR's epoch-based group commit, for example, includes two fsyncs in commit latency ([SiloR](https://www.read.seas.harvard.edu/~kohler/pubs/zheng14fast.pdf)), and Remote Flush Avoidance exists precisely because commit flushes dominate latency ([Haubenschild et al.](https://db.in.tum.de/~leis/papers/rethinkingLogging.pdf)).

### 3.14 `IOSQE_IO_LINK` (problem 14): Confirmed

The man page: linked requests "execute sequentially rather than concurrently", a failure cancels the rest of the chain with `-ECANCELED`, and links should be used "only when ordering is required" ([io_uring_linked_requests(7)](https://www.man7.org/linux/man-pages/man7/io_uring_linked_requests.7.html)). It is an ordering mechanism and also prevents the kernel from parallelizing the chain, the opposite of what a priority lane needs.

### 3.15 Umbra page sizes (problem 15): Confirmed

Umbra uses size classes starting at 64 KiB, each class doubling, with one virtual memory region per class ([Umbra, CIDR 2020](https://mail.vldb.org/cidrdb/papers/2020/p29-neumann-cidr20.pdf)).

---

## 4. Corrections to the First Review

1. **Problem 2 overstated (High → Medium).** Per-core logs are a proven, faster design when ordered by epochs or GSN. The first revised design's "one log per node" was weaker than the evidence; section 7.5 now uses per-worker logs with GSN ordering and Remote Flush Avoidance.
2. **Problem 5 overstated (High → Medium).** Wait-Die and No-Wait scale better on many cores than eager wait-for-graph detection. The first revised design's "lock queue + wait-for-graph detection" for all transactions is replaced by a hybrid (section 7.2).
3. **Problem 8 overstated.** Synchronous HNSW maintenance works in pgvector; it is a latency and recall trade-off, not a design error.
4. **Self-correction: "redo-only, no-steal" was inconsistent.** The first revised design put the newest version in place on pages of a paged hot store (open question 2 assumed paged) and also claimed a no-steal, redo-only log. A page holding an uncommitted in-place change cannot be written out under no-steal, so large transactions or memory pressure would stall. LeanStore keeps before-images in the WAL for exactly this reason ([Alhomssi and Leis](https://www.vldb.org/pvldb/vol16/p1426-alhomssi.pdf)). Section 7.5 now logs before-images (steal + undo); redo-only remains possible only for a design that keeps uncommitted writes in private write sets until commit.
5. **Version store refined.** "Bounded in-memory store with disk overflow" is replaced by eager pruning, separate OLTP and OLAP watermarks, a graveyard for OLAP-only tombstones, and cancellation as the last resort (section 7.3).
6. **Problem 1 refined in wording.** Thread-per-core works for single-partition workloads (ScyllaDB, Redpanda); the objection is specific to a general multi-model SQL engine.
7. **Problem 3 refined in wording.** Physical row IDs are fine for an ephemeral per-query CSR (DuckPGQ) and wrong only for a persistent one.
8. **Release facts verified** (section 11). The first review said they were unverified; they are now confirmed, with two wording notes on MySQL and DuckDB.

---

## 5. Revised Design Thesis

> **Unify the kernel, not the engines.** Only four things must be single and shared: the transaction timestamp authority, the log protocol, the catalog, and the snapshot contract. Everything else (layouts, indexes, executors, frontends) plugs into that narrow waist and can be added one at a time.

Design principles that follow:

1. **Shared-everything inside a node, shared-nothing between nodes.** Inside one machine, use optimistic-latch data structures that any core can read and write (LeanStore- and Umbra-style optimistic lock coupling). Keep thread-per-core only at the network and I/O edge, and partition only across nodes. *Evidence: 3.1.*
2. **Logical identity, physical location separately.** Every row gets a stable 64-bit `RowId` at insert. Nothing outside the storage layer stores physical addresses. *Evidence: 3.3.*
3. **Immutable large data, mutable small data.** Only the hot row store is updated in place on fixed-size pages. Columnar segments, CSR adjacency, and vector / text index segments are written once and replaced. *Evidence: 3.6, 3.9.*
4. **Bounded version memory by pruning, not by spilling.** Versions are pruned eagerly against separate OLTP and OLAP watermarks; OLAP-only garbage is moved out of the OLTP path; a transaction that would exceed the version budget is cancelled with a clear error. *Evidence: 3.4.*
5. **Parallel logs with explicit ordering.** One log protocol, physically one log per worker, ordered by global sequence numbers. *Evidence: 3.2.*
6. **Reuse before rewrite.** Own the transactional kernel, HTAP storage and OLTP fast path. Start the analytical query layer on an existing Rust engine. *Evidence: 3.10, 7.6.*
7. **One model at a time, behind explicit exit criteria.** SQL first; documents and graphs arrive as layers on the same kernel, each with its own semantic tests. *Evidence: 3.7.*

---

## 6. Architecture Overview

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
    ROUTE -->|"Scan / join / aggregate / traversal"| VEC["Vectorized pipelines (Arrow batches)"]

    subgraph Kernel ["Transactional kernel (the narrow waist)"]
        TS["Timestamp oracle: 64-bit start_ts / commit_ts"]
        LOG["Per-worker logs, GSN-ordered, remote flush avoidance"]
        CAT["Catalog (versioned, in the log)"]
        SNAP["Snapshot contract: scan(table, snapshot) -> batches"]
        LOCK["Row locks: no-wait / wait-die for short txns, queue + lazy deadlock check for long txns"]
    end

    FAST --> Kernel
    VEC --> Kernel

    subgraph Store ["Storage layouts behind the snapshot contract"]
        ROW["Hot row store: PK B+tree, 16 KiB pages, newest version in place"]
        VER["Version store: per-worker deltas, eager pruning, OLTP / OLAP watermarks, graveyard"]
        COL["Immutable columnar segments + delete bitmaps (Variant shredding)"]
        IDX["Per-segment indexes: zone maps, ART / bloom, CSR adjacency, HNSW, BM25"]
    end

    Kernel <--> Store
    COL --> OBJ["Optional object-store tier"]
```

How a write flows: the fast path or a DML pipeline locks the row, writes the new version into the hot row store in place, moves the old version into the worker's delta store, and appends one record (redo plus before-image) to the worker's own log, stamped with a GSN. Commit flushes that worker's log, and other workers' logs only when the transaction read data they wrote that is not yet durable.

How a scan flows: the scan asks each layout for batches visible at its snapshot. Columnar segments return Arrow batches filtered by their delete bitmap and `commit_ts` range; the hot row store returns rows newer than the last seal, plus graveyard entries if the scan is an OLAP transaction. The executor never knows which layout a row came from.

---

## 7. Key Decisions

### 7.1 Threading and scheduling

- **Within a node:** a shared buffer manager and B+tree with optimistic lock coupling (version-validated reads, exclusive latches only for writes and splits). One worker per hardware thread, any worker serves any transaction, as in LeanStore.
- **Edges:** one `io_uring` ring per core for network and disk I/O. Use separate rings (or ring-level `ioprio`) for latency-sensitive and background I/O, not `IOSQE_IO_LINK`.
- **Workload isolation:** separate **core pools** for OLTP and analytics (configurable split, adjustable at runtime), separate memory pools, and token-bucket I/O limits for analytics and background work. Analytics never runs on an OLTP core.
- **Analytics:** morsel-driven work stealing inside the analytics pool, as in DuckDB (DuckDB deep dive §23).
- *Evidence:* 3.1 (ScyllaDB, Redpanda, H-Store results, LeanStore); 3.11 (TiDB's isolation numbers).

### 7.2 Transactions and concurrency control

- **Timestamps:** 64-bit `start_ts` and `commit_ts` from a node-local oracle (hybrid logical clock in distributed mode). No wraparound, no freezing.
- **Default isolation:** Snapshot Isolation.
- **Write-write conflicts, short transactions** (fast path, single statements, anything the engine can retry on its own): **No-Wait or Wait-Die with automatic internal retry** and back-off. This is the scheme that scaled best on many cores in the evidence, and a retry is cheap because no client round trip was spent.
- **Write-write conflicts, long or interactive transactions** (multi-statement client transactions, bulk DML): **queue on the row lock** and run deadlock detection **lazily**, only after a wait exceeds a threshold (PostgreSQL's `deadlock_timeout` model), picking the transaction with the fewest changes as victim (InnoDB's rule). Per-transaction `NOWAIT` and lock timeouts are available.
- **Serializable:** a later milestone. Options to evaluate: SSI in the PostgreSQL style (`predicate.c`, PostgreSQL deep dive §18) or precision locking as in HyPer ([HyPer MVCC](https://db.in.tum.de/~muehlbau/papers/mvcc.pdf)).
- *Evidence:* 3.5 (Yu et al., InnoDB and PostgreSQL docs).

### 7.3 Version storage and garbage collection

- **Newest version in place** in the hot row store, with old versions as backward deltas in **per-worker delta stores** (HyPer's in-place updates with undo-buffer deltas; LeanStore's partitioned delta indexes). Very hot rows may keep deltas inline.
- **Eager pruning:** when a chain is traversed or extended, versions not visible to any active transaction are removed immediately, which bounds chain length by the number of active transactions (Freitag et al.).
- **Two watermarks:** the oldest active OLTP `start_ts` and the newest active OLAP `start_ts` are tracked separately, and versions in the gap between them are pruned. OLTP garbage is collected cooperatively by each worker at commit (transaction-level GC).
- **Graveyard:** tombstones needed only by running OLAP transactions are moved out of the primary index into a per-index graveyard that OLTP never reads.
- **Budget:** version memory has a hard budget. When it is reached, the oldest OLAP transaction is offered the last sealed snapshot if the session allows it, and otherwise cancelled with a clear error. No disk spill on the version path.
- **Long analytical reads** read sealed columnar segments (immutable, with `commit_ts` ranges) plus the hot store at their snapshot, so most of their data never needs row versions at all.
- **EBR** remains, only to free memory safely under optimistic readers.
- *Evidence:* 3.4 (Freitag et al., Alhomssi and Leis, TiDB GC, Wu et al., HyPer).

### 7.4 Storage layouts and identity

- **`RowId`:** 64-bit, assigned at insert, never reused, never changes. Primary-key B+tree leaves store the newest version and the `RowId`. Secondary indexes on the hot store map `key -> PK` (logical pointers), accepting a double lookup for non-covering reads because index entries then change only when indexed columns change (Wu et al.; MySQL deep dive §15).
- **Hot row store:** fixed 16 KiB pages, CRC32C checksums, torn-page protection by full-page images in the log after each checkpoint (one mechanism).
- **Columnar segments:** immutable files of ~122,880-row groups with 2,048-row vectors, zone maps and lightweight encodings, as in DuckDB (DuckDB deep dive §14). Updates and deletes against sealed data become **delete bitmaps** plus a new version in the hot store, as in SingleStore; merges rewrite segments copy-on-write and switch them in with one log record.
- **Semi-structured data:** a binary `Variant` type. At seal time, frequent paths with stable types are shredded into typed sub-columns following the **Apache Parquet Variant shredding layout**, including its rules for missing vs null and for values whose type does not match the shredded column (they stay in the binary `value` column). Shredding is per segment, and the spec already allows different files to shred differently, so the reader must handle mixed segments.
- **Graph adjacency:** edges are rows in an edge table (`src RowId`, `dst RowId`, label, properties). Each sealed edge segment gets a CSR index over `src` and one over `dst`, with a per-segment dense remap. A traversal merges CSR slices with recent edges from the hot store and filters by snapshot and delete bitmaps. This sits between DuckPGQ (CSR per query) and Kùzu (persistent CSR, single writer).
- **Vector and full-text indexes:** default is **per sealed segment, built asynchronously**, with an exact brute-force scan over the unsealed tail (LanceDB's model). The tail is bounded by sealing on size, not only on time, because tail scan cost grows with it. A per-index **synchronous** option maintains the index in the commit path for workloads that need it, with pgvector's known costs (slower inserts, post-filtering) documented. Filtered vector search uses iterative scanning so filters do not silently shorten results.
- *Evidence:* 3.3, 3.6, 3.7, 3.8, 3.9.

### 7.5 Log, checkpoint and recovery

- **Per-worker logs** (one log per worker thread, appended without a shared latch). Records carry a **global sequence number** taken from the pages they touch, so recovery can order dependent changes across logs; commit flushes only the worker's own log unless the transaction depends on another worker's unflushed changes (**Remote Flush Avoidance**). This is the design measured in Haubenschild et al.; SiloR's epoch ordering is the simpler alternative if page-level GSNs prove awkward for the columnar side.
- **Records:** physiological redo plus **before-images** for in-place row changes (steal + undo), structural records for page splits and segment switch-ins, FPIs for hot pages. Recovery replays redo across logs in GSN order, then rolls back transactions that did not commit. The first review's redo-only claim is withdrawn (section 4, item 4).
- **Checkpoints:** continuous, incremental checkpoints of hot-store shards triggered by log volume, plus a manifest of live segments, so log size and recovery time stay bounded.
- **CDC and replication** read the merged, GSN-ordered stream.
- **Distributed mode:** the Raft log of each range is that range's log; a node does not keep a second log for replicated data (TiKV's dedicated Raft Engine shows the I/O saved). Cross-range transactions use a parallel-commit style protocol (CockroachDB) with one consensus round trip in the common case, and the document says so plainly.
- *Evidence:* 3.2 (SiloR, Haubenschild et al., CockroachDB, TiKV).

### 7.6 Query layer

- **Phase 1 reuses Apache DataFusion** (Arrow-native, vectorized, extensible Rust query engine) for parsing, planning and analytical execution, with a custom table provider implementing the snapshot contract. DataFusion is already the query layer of InfluxDB 3, Apple's DataFusion Comet, delta-rs, iceberg-rust and GreptimeDB, and has a SIGMOD 2024 paper ([InfluxData](https://www.influxdata.com/blog/datafusion-2025-influxdb/)).
- **Known gaps to own later, only if measured:** DataFusion's join-order search is simpler than DPHyp (DuckDB deep dive §11, MySQL deep dive §11), and its execution is pull-based async streams rather than push pipelines. Replace the join orderer first; replace execution only if profiles show scheduler overhead dominating.
- **OLTP fast path:** owned code. A plan classifier sends PK point reads, point updates and small inserts to an interpreted executor on the B+tree with prepared-statement caching and no batch allocation.
- **Frontends:** SQL over PGWire first. Graph queries arrive as **SQL/PGQ** (`GRAPH_TABLE ... MATCH`, SQL:2023), the route DuckPGQ took over existing tables; a Cypher subset can lower to the same operators later. A document API comes last, as a documented subset with its own semantic test suite.

### 7.7 Extensions

- Internal modules: static Rust traits.
- User functions, triggers and validators: WebAssembly components (`wasmtime`) with memory and fuel limits, called once per vector, not per row.

### 7.8 Reliability engineering

- **Deterministic simulation testing from the first commit:** all time, randomness, disk and network go through an injected environment; one seed reproduces any failure. Fault injection covers torn writes, lost unsynced writes, bit flips, and crashes mid-merge and mid-checkpoint. With per-worker logs, it must also cover crashes where some logs are flushed and others are not.
- **Differential SQL testing:** sqllogictest corpora (SQLite's and DuckDB's), compared against PostgreSQL for the supported dialect.
- **Model checking** of the GSN recovery protocol and the cross-range commit protocol (TLA+ or Stateright) before distributed mode.
- `unsafe` confined to the I/O, buffer and vector-kernel crates.

---

## 8. Decision Comparison: Blueprint vs. Revised

| Area | Blueprint (StrataDB) | Revised proposal (revision 2) | Why |
|---|---|---|---|
| Intra-node concurrency | Thread-per-core shard owns hot keys | Shared-everything, optimistic latching; thread-per-core only for I/O | Multi-partition work collapses partitioned designs (3.1) |
| Workload isolation | Same cores, cooperative yields | Separate core, memory and I/O pools | Interference numbers in TiDB's paper (3.11) |
| Write conflicts | Wait-Die everywhere | No-Wait / Wait-Die with internal retry for short txns; queue + lazy deadlock check for long txns | Abort cost vs detection cost (3.5) |
| Version GC | EBR on in-memory chains | Eager pruning, OLTP / OLAP watermarks, graveyard, hard budget with cancel | Long OLAP reads (3.4) |
| Row identity | `(RowGroupId, Offset)` | Stable logical `RowId`, logical index pointers | Compaction moves rows (3.3) |
| Large data writes | Variable pages up to 2 MiB, FPI or doublewrite | Immutable segments, copy-on-write switch-in | Torn pages and WAL volume (3.6) |
| Graph | Separate CSR storage layer | CSR per sealed segment over edge tables, SQL/PGQ first | CSR update cost (3.9) |
| Vector / text | Synchronous in commit | Async per segment with bounded exact tail; sync as an option | Both cost something (3.8) |
| Log | "Single sharded WAL", ordering unspecified | Per-worker logs, GSN order, remote flush avoidance, before-images | Parallel logging evidence (3.2) |
| Distributed commit | Percolator, "no 2PC" claim | Raft log per range; parallel-commit style protocol, stated plainly | CockroachDB, TiKV (3.2) |
| Query layer | Custom IR, optimizer, executor | DataFusion first, own the join orderer and fast path | Size and schedule (3.10) |
| Frontends | SQL + MQL + Cypher at once, "1:1" | SQL, then SQL/PGQ, then document subset, each with semantic tests | Semantics differ (3.7) |

---

## 9. Roadmap with Exit Criteria

Effort figures are rough planning ranges for a small team, not commitments.

| Phase | Scope | Exit criteria |
|---|---|---|
| **0. Kernel + simulation** | Environment abstraction, per-worker logs with GSN and remote flush avoidance, hot-row B+tree with OLC, timestamps, hybrid lock manager, delta store with eager pruning, recovery (redo + undo), DST harness | Zero lost committed writes across 100k+ simulated crash cycles, including partial multi-log flushes; YCSB A/B/C single-node baseline recorded; log throughput scales with workers |
| **1. SQL OLTP** | PGWire, DataFusion integration, fast path, catalog, secondary indexes | Passes the chosen sqllogictest subset; TPC-C runs with SI; abort and retry rates reported per transaction type; p99 targets set from measurements |
| **2. HTAP storage** | Seal / merge to columnar segments, delete bitmaps, zone maps, core pools, OLAP watermark and graveyard | TPC-H / ClickBench within an agreed factor of DuckDB on the same hardware; **CH-benCHmark**: OLTP throughput with concurrent analytics stays within an agreed bound of the no-analytics baseline (TiDB reports at most 10% with separate nodes, a useful reference); version memory stays flat during a long scan |
| **3. Semi-structured** | `Variant` type, Parquet-compatible shredding, path pushdown | Files readable by another Parquet Variant reader; JSON path queries on shredded data reach typed-column scan speed |
| **4. Graph** | Edge tables, per-segment CSR, `PathExpand`, SQL/PGQ, WCOJ for cyclic patterns | LDBC SNB Interactive / BI subset runs correctly; multi-hop latency measured against a SQL-join baseline and against DuckPGQ |
| **5. Search** | Per-segment HNSW and BM25, bounded exact tail, optional sync index | Recall and latency on standard ANN and text benchmarks; commit latency unchanged for async indexes; filtered queries return the requested row count |
| **6. Distributed** | Range partitioning, Raft per range, parallel-commit style cross-range protocol, object-store tier | Jepsen-style tests pass for SI; model-checked commit protocol |
| **7. Document API** | Document subset with semantic test suite | Documented compatibility matrix; differential tests against the reference system for the supported subset |

Size expectation: phases 0–2 are a substantial single-node HTAP engine (own code likely 60k–120k lines on top of DataFusion and Arrow, and that is a lower bound given DuckDB's ~778k lines in `src/`); the full scope through phase 7 is several times that.

---

## 10. Open Questions to Settle Before Phase 0

1. **Target deployment first:** embedded library, single-node server, or both?
2. **Hot-store size limit:** in-memory hot store (simpler; redo-only becomes possible if uncommitted writes stay in private write sets) or fully paged (LeanStore / Umbra style; needs before-images in the log). The proposal assumes paged.
3. **Log ordering scheme:** page-level GSN (finer, needs page LSN/GSN fields everywhere) or SiloR-style epochs (simpler, adds up to one epoch of commit latency).
4. **Seal policy:** size-based sealing is required to bound the vector-index tail; decide the time-based and temperature-based parts and the default analytical freshness.
5. **Version budget policy:** default budget, and whether an over-budget OLAP query falls back to the last sealed snapshot or is cancelled.
6. **Default isolation for analytics:** exact snapshot vs last sealed snapshot, per session.
7. **DataFusion fit:** benchmark push vs pull overhead and join-order quality on TPC-H / JOB before deciding what to replace.
8. **Licensing and compatibility scope** for any non-SQL wire protocols.

---

## 11. Re-check of the 2026 Release Claims

| Claim in the research docs | Finding | Source |
|---|---|---|
| PostgreSQL 19 released 2026-11-19 | Confirmed. Release notes list 2026-11-19. I/O-related changes include automatic scaling of I/O workers (`io_min_workers` / `io_max_workers` replace `io_workers`), an `IO` option for `EXPLAIN ANALYZE`, streaming reads for more index types, scans that can set all-visible bits, `REPACK` replacing `VACUUM FULL` / `CLUSTER`, and `lz4` as the default TOAST compression | [Release notes](https://www.postgresql.org/docs/19/release-19.html) |
| DuckDB 2.0.0 LTS "Cinnamon Teal", 2026-10-21 | Confirmed: LTS supported until at least October 2027; `quack` extension serves databases over the Quack protocol (server mode); `CONNECT` statement; new PEG parser; async I/O; files written by 2.0 cannot be read by older versions | [Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200) |
| DuckDB 2.0.1 LTS, 2026-11-20 | Confirmed: first patch release of the 2.0 LTS line (bug fixes, performance and security) | [Announcement](https://duckdb.org/2026/11/20/announcing-duckdb-201) |
| MySQL 9.7 LTS; 26.10 calendar versioning | Confirmed with a wording note. 9.7 is an LTS line (9.7.2 shipped in July 2026). Calendar versions (`YY.M`) apply to **Innovation** releases: 26.7.0 (July 2026) was the first, 26.10 is October 2026. Oracle states the first calendar-versioned **LTS** will be 28.4 (April 2028). The repo's "MySQL 9.7 LTS / 26.10" is accurate as long as 26.10 is read as an Innovation release. The "April 2026" date for 9.7 in the MySQL deep dive was not checked directly | [July 2026 releases](https://blogs.oracle.com/mysql/mysql-july-2026-ga-releases-now-available), [release model](https://blogs.oracle.com/mysql/a-more-predictable-mysql-release-model-calendar-versions-lts-and-innovation) |
| DuckDB commit `d9a13d1` | The current `main` HEAD at the time of this pass is `d9a13d1` (2026-12-14), matching the researched commit | Sparse clone of `duckdb/duckdb` |

---

## 12. Sources

Papers:

- Neumann and Freitag, *Umbra: A Disk-Based System with In-Memory Performance*, CIDR 2020. https://mail.vldb.org/cidrdb/papers/2020/p29-neumann-cidr20.pdf
- Leis and Dietrich, LeanStore overview paper, PVLDB vol. 17 (2024). https://vldb.org/pvldb/vol17/p4536-leis.pdf
- Alhomssi and Leis, *Scalable and Robust Snapshot Isolation for High-Performance Storage Engines*, VLDB 2023. https://www.vldb.org/pvldb/vol16/p1426-alhomssi.pdf
- Haubenschild et al., *Rethinking Logging, Checkpoints, and Recovery for High-Performance Storage Engines*, SIGMOD 2020. https://db.in.tum.de/~leis/papers/rethinkingLogging.pdf
- Freitag et al., *Memory-Optimized Multi-Version Concurrency Control for Disk-Based Database Systems*, VLDB 2022. https://www.vldb.org/pvldb/vol15/p2797-freitag.pdf
- Neumann, Mühlbauer and Kemper, *Fast Serializable MVCC for Main-Memory Database Systems* (HyPer), SIGMOD 2015. https://db.in.tum.de/~muehlbau/papers/mvcc.pdf
- Wu et al., *An Empirical Evaluation of In-Memory Multi-Version Concurrency Control*, VLDB 2017. https://www.vldb.org/pvldb/vol10/p781-Wu.pdf
- Yu et al., *Staring into the Abyss: An Evaluation of Concurrency Control with One Thousand Cores*, VLDB 2014. https://people.csail.mit.edu/devadas/pubs/1000cores.pdf
- Zheng et al., *Fast Databases with Fast Durability and Recovery Through Multicore Parallelism* (SiloR), OSDI 2014. https://www.read.seas.harvard.edu/~kohler/pubs/zheng14fast.pdf
- Huang et al., *TiDB: A Raft-based HTAP Database*, VLDB 2020. https://www.cs.purdue.edu/homes/csjgwang/CloudNativeDB/TiDBVLDB20.pdf
- Prout et al., *Cloud-Native Transactions and Analytics in SingleStore*, SIGMOD 2022. https://images.go.singlestore.com/Web/MemSQL/%7Bd1e77ba1-0e3e-4194-8438-2e289cb2b87c%7D_research-paper-cloud-native-transactions-and-analytics-in-singlestore.pdf
- ten Wolde et al., DuckPGQ demo paper (SQL/PGQ in DuckDB), PVLDB vol. 16 (2023). https://www.vldb.org/pvldb/vol16/p4034-wolde.pdf
- Feng et al., *Kùzu Graph Database Management System*, CIDR 2023. https://cs.uwaterloo.ca/~ssalihog/papers/kuzu-tr.pdf

Documentation and engineering write-ups:

- ScyllaDB shard-per-core architecture. https://www.scylladb.com/product/technology/shard-per-core-architecture/
- Redpanda architecture. https://docs.redpanda.com/24.3/get-started/architecture
- CockroachDB, Parallel Commits. https://www.cockroachlabs.com/blog/parallel-commits/
- InfoQ, Raft Engine in TiKV. https://www.infoq.com/articles/raft-engine-tikv-database
- TiDB garbage collection overview. https://docs.pingcap.com/tidb/dev/garbage-collection-overview/
- MySQL 9.7 manual, InnoDB deadlock detection. https://dev.mysql.com/doc/refman/9.7/en/innodb-deadlock-detection.html
- PostgreSQL 19 docs, lock management (`deadlock_timeout`). https://www.postgresql.org/docs/19/runtime-config-locks.html
- PostgreSQL `io_method` parameter. https://postgresqlco.nf/doc/en/param/io_method/
- io_uring_linked_requests(7). https://www.man7.org/linux/man-pages/man7/io_uring_linked_requests.7.html
- Apache Parquet, Variant shredding. https://parquet.apache.org/docs/file-format/types/variantshredding/
- pgvector README. https://github.com/pgvector/pgvector
- Neon, pgvector parallel HNSW builds. https://neon.com/blog/pgvector-30x-faster-index-build-for-your-vector-embeddings
- LanceDB, reindexing. https://docs.lancedb.com/indexing/reindexing
- InfluxData, DataFusion in 2025. https://www.influxdata.com/blog/datafusion-2025-influxdb/

Release announcements: see section 11.

---

## 13. Change Log

**Revision 2 (2026-12-14), evidence pass**

- Added section 3 (evidence check per problem, with sources), section 4 (corrections), section 11 (2026 release re-check) and section 12 (sources); renumbered the design sections to 5–10.
- Problem 2 lowered from High to Medium and reworded: per-core logs are valid with an ordering scheme; the gap is the missing ordering and commit rules and the "no 2PC" claim.
- Problem 5 lowered from High to Medium and reworded: Wait-Die scales; the gap is the queuing claim and the missing policy for long transactions.
- Problem 8 reworded: synchronous index maintenance works (pgvector) at a cost.
- Problems 1, 3, 4, 10 reworded with evidence; problem 10 now cites a measured DuckDB line count.
- Design: log changed from "one log per node, redo-only, no-steal" to per-worker logs with GSN ordering, remote flush avoidance and before-images (7.5).
- Design: concurrency control changed from "lock queue + wait-for graph for all" to a hybrid of No-Wait / Wait-Die with retry for short transactions and lazy deadlock detection for long ones (7.2).
- Design: version store changed from "bounded memory with disk overflow" to eager pruning, separate OLTP / OLAP watermarks, a graveyard and a hard budget (7.3).
- Design: vector indexes keep the async per-segment default but bound the tail by size, add a synchronous option and iterative filtered search (7.4).
- Roadmap and open questions updated to match (sections 9 and 10).
- Per-database slips: added PostgreSQL 19's `io_workers` change and the DuckDB `Quack` wording note; the 2026 release facts are now confirmed.

**Revision 1 (2026-12-14)**

- First review of the blueprint and the first revised proposal.
