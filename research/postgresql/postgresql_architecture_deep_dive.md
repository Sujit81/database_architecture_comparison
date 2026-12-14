# PostgreSQL Architecture Deep Dive

**Inspected Repository:** `https://github.com/postgres/postgres`  
**Inspected Commit:** [`1b7e95c5d76d4945cb60d1697a3a0846e52e35ce`](https://github.com/postgres/postgres/tree/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce) (`20devel`, post-PostgreSQL 19 release)  
**Latest Stable Release (as of 2026-12-14):** PostgreSQL 19 (released November 19, 2026)  
**Investigation Date:** 2026-12-14

---

## 1. Executive Summary

PostgreSQL is a multi-process, object-relational database management system (ORDBMS) engineered around extensibility, strict ACID compliance, and a unified, shared-memory-coordinated process-per-connection architecture. Originating from Michael Stonebraker's POSTGRES project at UC Berkeley in 1986 as a successor to Ingres, PostgreSQL's core design rejects fixed-type relational rigidity in favor of catalog-driven extensibility for data types, operators, index access methods, and table access methods.

At runtime, a parent `postmaster` process initializes a shared memory segment (housing the shared buffer pool, write-ahead log buffers, lock tables, and process array) and forks a dedicated operating system process (`postgres` backend) for each client connection. Queries flow through a five-stage pipeline: Lexer/Parser (Flex/Bison), Parse Analysis & Rule/View Rewriting, Cost-Based Query Optimizer (dynamic programming + GEQO), Volcano-style Demand-Pull Executor (with flat-step expression evaluation and optional LLVM JIT compilation), and Storage/Transaction Managers. Concurrency is governed by Multi-Version Concurrency Control (MVCC) using append-only tuple versioning in heap pages (`xmin`/`xmax` transaction IDs) paired with `VACUUM` garbage collection, while durability is guaranteed by physical Write-Ahead Logging (WAL) with Full-Page Writes.

---

## 2. Database History and Evolution

PostgreSQL's architecture reflects four decades of evolutionary adaptation from academic research prototype to enterprise-grade OLTP/HTAP engine:

```mermaid
timeline
    title PostgreSQL Architectural Evolution
    1986 : POSTGRES paper (Stonebraker & Rowe) : No-overwrite storage, QUEL, extensibility
    1994-1996 : Postgres95 -> PostgreSQL 6.0 : SQL parser replaces POSTQUEL, open-source community
    1999 : PostgreSQL 6.5 : MVCC replaces table-level locking
    2001 : PostgreSQL 7.1 : Write-Ahead Logging (WAL) replaces no-overwrite storage
    2005 : PostgreSQL 8.0-8.1 : Native Win32 port, Autovacuum introduced
    2010 : PostgreSQL 9.0 : Built-in Streaming Physical Replication & Hot Standby
    2014 : PostgreSQL 9.4 : Logical Decoding & JSONB
    2016 : PostgreSQL 9.6 : Parallel Query Execution (SeqScan, Join, Agg)
    2017-2019 : PostgreSQL 10-12 : Declarative Partitioning, JIT (LLVM), Pluggable Table AM
    2023-2026 : PostgreSQL 16-19+ : Asynchronous I/O (io_uring/worker), Direct I/O, Incremental Backup, Logical Sequence Sync
```

**Diagram Explanation:** The timeline traces PostgreSQL's transition from its 1986 Berkeley research roots (no-overwrite storage and POSTQUEL) through foundational shifts—MVCC (1999), WAL (2001), built-in streaming replication (2010), parallel query (2016), and modern hardware-aware Asynchronous/Direct I/O (`src/backend/storage/aio/`).

- **1986–1994 (UC Berkeley POSTGRES):** Designed by Michael Stonebraker and Lawrence Rowe ([*The Design of POSTGRES*, SIGMOD 1986](https://dsf.berkeley.edu/papers/ERL-M85-95.pdf)) to support complex objects, user-defined types/access methods, active rules, and simplified crash recovery via a "no-overwrite" storage manager.
- **1994–1996 (Postgres95 & PostgreSQL 6.0):** Andrew Yu and Jolly Chen replaced POSTQUEL with SQL; the open-source PostgreSQL Global Development Group formed in 1996.
- **1999 (v6.5):** Replaced coarse table-level read/write locking with Multi-Version Concurrency Control (MVCC), allowing readers and writers not to block each other.
- **2001 (v7.1):** Replaced the original no-overwrite time-travel storage model with Write-Ahead Logging (WAL) for crash recovery and performance, necessitating explicit `VACUUM` to reclaim dead tuple space.
- **2010–2026 (v9.0–v19/20devel):** Added built-in physical streaming replication (9.0), logical decoding (9.4), parallel query execution via dynamic shared memory (9.6), LLVM JIT compilation (11), Table Access Method API (12), and in recent releases (18–20devel) an Asynchronous & Direct I/O subsystem (`src/backend/storage/aio/`), modular `ShmemCallbacks` registration (`src/include/storage/subsystemlist.h`), and enhanced logical replication of sequences (`sequencesync.c`).

---

## 3. Original Architectural Philosophy

PostgreSQL's original design was shaped by 1980s Unix workstation assumptions:

1. **Process-per-Connection Isolation:** Multi-threading was immature and non-portable across 1980s/1990s Unix variants. Using `fork()` gave every client connection hardware-enforced virtual memory isolation: a bug or memory leak in one backend (or user-written C extension) would not corrupt another session's local state, though shared memory corruption still triggers cluster-wide restart.
2. **Catalog-Driven Extensibility:** Rather than hardcoding data types, operators, and index types into the parser and executor, PostgreSQL resolves types (`pg_type`), functions (`pg_proc`), operators (`pg_operator`), and access methods (`pg_am`) dynamically from system catalogs.
3. **OS Page Cache Cooperation (Buffered I/O):** Historically, PostgreSQL assumed a modest `shared_buffers` pool backed by the OS kernel's page cache for read-ahead and dirty page writeback. As NVMe SSDs and 100+ GiB RAM servers emerged, double buffering and synchronous `fdatasync()` bottlenecks motivated the modern `src/backend/storage/aio/` Direct I/O and `io_uring` subsystem.
4. **In-Heap MVCC:** Rather than maintaining a separate rollback/undo segment (as in Oracle or InnoDB), PostgreSQL stores all tuple versions directly in the heap pages, trading write amplification and periodic `VACUUM` overhead for instant rollbacks (`O(1)` abort) and zero undo-log reconstruction during reads.

---

## 4. Repository Structure and Navigation

The backend source lives under [`src/backend/`](https://github.com/postgres/postgres/tree/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend) with headers in [`src/include/`](https://github.com/postgres/postgres/tree/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/include), built via either Autoconf/Make or Meson (`meson.build`).

```mermaid
flowchart TD
    Main["main/main.c"] --> Postmaster["postmaster/postmaster.c"]
    Postmaster --> IPC["storage/ipc/ipci.c & Shmem"]
    Postmaster --> Tcop["tcop/postgres.c & pquery.c"]
    Tcop --> LibPQ["libpq/pqcomm.c & auth.c"]
    Tcop --> Parser["parser/gram.y & analyze.c"]
    Parser --> Rewrite["rewrite/rewriteHandler.c"]
    Rewrite --> Optimizer["optimizer/plan/planner.c"]
    Optimizer --> Executor["executor/execMain.c"]
    Executor --> JIT["jit/llvm/llvmjit_expr.c"]
    Executor --> Access["access/heap & nbtree & transam"]
    Access --> Storage["storage/buffer & aio & lmgr"]
    Storage --> Replication["replication/walsender & logical"]
```

**Diagram Explanation:** Top-down subsystem dependency map from process entry (`main/main.c`) through postmaster orchestration, traffic cop (`tcop/`), frontend/backend protocol (`libpq/`), SQL compilation (`parser/`, `rewrite/`, `optimizer/`), execution (`executor/`, `jit/`), access methods (`access/`), and shared storage/locking/AIO (`storage/`).

| Subsystem Directory | Responsibility | Key Entry Files / Symbols |
|---|---|---|
| `src/backend/main/` | Process entry & mode dispatch | [`main.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/main/main.c) (`main`) |
| `src/backend/postmaster/` | Parent daemon, child lifecycle, bgworkers | [`postmaster.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/postmaster/postmaster.c) (`PostmasterMain`, `ServerLoop`, `BackendStartup`) |
| `src/backend/tcop/` | Traffic cop, command loop, portal execution | [`postgres.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/tcop/postgres.c) (`PostgresMain`, `exec_simple_query`), [`pquery.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/tcop/pquery.c) (`PortalRun`) |
| `src/backend/libpq/` | Wire protocol v3, TLS, authentication | [`auth.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/libpq/auth.c) (`ClientAuthentication`) |
| `src/backend/parser/` | Lexing, Bison parsing, semantic analysis | `gram.y`, `scan.l`, `analyze.c` |
| `src/backend/rewrite/` | View expansion & rule rewriting | `rewriteHandler.c` |
| `src/backend/optimizer/` | Path generation, cost estimation, plan creation | [`planner.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/optimizer/plan/planner.c) (`standard_planner`), [`allpaths.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/optimizer/path/allpaths.c) |
| `src/backend/executor/` | Volcano plan execution, parallel workers | [`execMain.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/executor/execMain.c) (`ExecutePlan`), [`execParallel.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/executor/execParallel.c) |
| `src/backend/access/` | Heap AM, MVCC, VACUUM, WAL, B-tree/GIN/GiST | [`heapam.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/access/heap/heapam.c), [`xlog.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/access/transam/xlog.c), [`nbtsearch.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/access/nbtree/nbtsearch.c) |
| `src/backend/storage/` | Buffer pool, AIO, lock manager, IPC/shmem | [`bufmgr.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/storage/buffer/bufmgr.c), [`ipci.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/storage/ipc/ipci.c), [`aio/README.md`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/storage/aio/README.md) |
| `src/backend/utils/mmgr/` | Hierarchical `MemoryContext` & DSA | `mcxt.c`, `aset.c`, `generation.c`, `slab.c`, `bump.c`, `dsa.c` |
| `src/backend/replication/` | Physical & logical replication | `walsender.c`, `walreceiver.c`, `logical/decode.c`, `logical/reorderbuffer.c` |

---

## 5. Overall System Architecture

A PostgreSQL cluster (instance) consists of a shared memory region, a set of on-disk data/WAL files (`$PGDATA`), and a coordinated hierarchy of OS processes.

```mermaid
flowchart TB
    Client["Client Application (libpq / JDBC / psycopg)"] -->|TCP or Unix Socket| PM["Postmaster Process"]
    PM -->|forks on connect| BE1["Backend Process 1 (PostgresMain)"]
    PM -->|forks on connect| BE2["Backend Process 2 (PostgresMain)"]
    PM -->|manages| BG["Auxiliary & Background Processes"]
    subgraph BG ["Background Processes"]
        CP["Checkpointer"]
        BGW["Background Writer"]
        WW["WAL Writer"]
        AV["Autovacuum Launcher & Workers"]
        WS["WAL Sender / Receiver"]
        PW["Parallel Workers"]
    end
    BE1 <--> SHMEM
    BE2 <--> SHMEM
    BG <--> SHMEM
    subgraph SHMEM ["Shared Memory Segment (ipci.c)"]
        SB["Shared Buffers (8 KiB pages)"]
        WB["WAL Buffers"]
        LT["Lock & Predicate Lock Tables"]
        PA["ProcArray & XID State"]
        AIO["AIO Ring / Handles"]
    end
    SHMEM <--> DISK["Disk Storage ($PGDATA: base/, pg_wal/)"]
```

**Diagram Explanation:** The `postmaster` listens for incoming connections and spawns `Backend` processes. All backends and auxiliary processes attach to the single SysV/POSIX `mmap` shared memory segment initialized by `CreateSharedMemoryAndSemaphores()` (`src/backend/storage/ipc/ipci.c`), coordinating buffer access, locking, transaction visibility (`ProcArray`), WAL writes, and AIO handles.

---

## 6. Process and Thread Architecture

PostgreSQL is **strictly multi-process** for client connections and background services (no multi-threaded query execution within a single backend, though `method_worker.c` in AIO uses worker processes and LLVM/external libraries may use internal threads).

- **Startup Dispatch (`src/backend/main/main.c`):** `main()` calls `MemoryContextInit()`, `set_stack_base()`, `check_root()`, and inspects `argv[1]` via `parse_dispatch_option()` to enter `PostmasterMain` (normal server), `PostgresSingleUserMain` (`--single`), `BootstrapModeMain` (`--boot`/`--check`), or `SubPostmasterMain` (`--forkchild` on `EXEC_BACKEND` platforms like Windows).
- **Postmaster (`src/backend/postmaster/postmaster.c`):** `PostmasterMain()` loads GUCs (`postgresql.conf`), calls `RegisterBuiltinShmemCallbacks()` and `CreateSharedMemoryAndSemaphores()`, starts auxiliary processes (Checkpointer, BgWriter, WalWriter, Autovacuum, Archiver, SysLogger), and enters `ServerLoop()` (`postmaster.c:1677`).
- **Connection Forking:** When a socket accepts a connection, `ServerLoop()` calls `BackendStartup(&s)` (`postmaster.c:3600`), which forks a child that initializes its `PGPROC` slot, runs `ClientAuthentication()`, and enters `PostgresMain()`.
- **Crash Handling:** If any backend exits abnormally (`SIGSEGV`/`SIGABRT`), `postmaster` assumes shared memory may be corrupted, sends `SIGQUIT` to all other backends/workers, reinitializes shared memory, and triggers crash recovery (`StartupXLOG`).

---

## 7. Client-Server and Network Architecture

PostgreSQL communicates over TCP/IP or Unix domain sockets using the **Frontend/Backend Protocol v3** (`src/backend/libpq/pqcomm.c`).

- **Framing:** Every message after the initial `StartupMessage` consists of a 1-byte message type tag, a 4-byte big-endian length (including self), and payload bytes.
- **Simple Query vs. Extended Query:**
  - **Simple Query (`'Q'`):** Handled by `exec_simple_query()` (`src/backend/tcop/postgres.c:1043`). Sends SQL text; server parses, rewrites, plans, executes, and streams `RowDescription` + `DataRow` + `CommandComplete` + `ReadyForQuery`.
  - **Extended Query (`'P'`/`'B'`/`'E'`/`'S'`):** Separates Parse (`exec_parse_message`), Bind (`exec_bind_message`), Execute (`exec_execute_message`), and Sync. Enables prepared statement reuse, binary parameter/result encoding (`format=1`), and cursor-like row-count limits (`max_rows` in `Execute`).
- **Connection Pooling:** Because each connection maps 1:1 to an OS process with its own local `MemoryContext`s and catalog/relation caches (`relcache`, `catcache`), PostgreSQL relies on external poolers (PgBouncer, Pgpool-II) for high-concurrency connection multiplexing.

```mermaid
sequenceDiagram
    participant C as Client (libpq)
    participant PM as Postmaster
    participant BE as Backend Process
    C->>PM: TCP Connect + StartupMessage (user, database)
    PM->>BE: fork() / BackendStartup()
    BE->>C: Authentication Request (e.g., SCRAM-SHA-256)
    C->>BE: Password / SASL Response
    BE->>C: AuthenticationOk + BackendKeyData + ReadyForQuery ('I')
    C->>BE: Parse ('P') + Bind ('B') + Execute ('E') + Sync ('S')
    BE->>C: ParseComplete + BindComplete + RowDescription + DataRow* + CommandComplete + ReadyForQuery ('I')
```

**Diagram Explanation:** End-to-end Frontend/Backend v3 protocol interaction from TCP handshake through SCRAM-SHA-256 authentication and pipelined Extended Query execution.

---

## 8. Connection and Authentication Lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant Postmaster
    participant Backend
    participant HBA as pg_hba.conf
    Client->>Postmaster: TCP Connect + SSLRequest
    Postmaster->>Backend: BackendStartup() -> fork()
    Backend->>Client: 'S' (TLS Ready) -> TLS Handshake
    Client->>Backend: StartupMessage (user, database)
    Backend->>HBA: ClientAuthentication() -> hba_getauthmethod()
    Backend->>Client: AuthenticationSASL (SCRAM-SHA-256)
    Client->>Backend: SASLInitialResponse / SASLResponse
    Backend->>Client: AuthenticationOk + ReadyForQuery
```

**Diagram Explanation:** Connection establishment and authentication flow inside `ClientAuthentication()` (`src/backend/libpq/auth.c:376`).

1. **Socket Accept & Fork:** `ServerLoop()` accepts the socket and calls `BackendStartup()`.
2. **Startup Packet & TLS:** `ProcessStartupPacket()` negotiates SSL/TLS (`SSLRequest`) or GSSAPI encryption before reading the `StartupMessage` containing `user`, `database`, and session GUC options.
3. **HBA & Authentication (`src/backend/libpq/auth.c`):** `ClientAuthentication(Port *port)` (`auth.c:376`) evaluates `pg_hba.conf` rules top-to-bottom matching connection type (`local`/`host`/`hostssl`), database, user, and client CIDR. Supported methods include `scram-sha-256`, `md5`, `cert`, `peer`, `ldap`, `gss`, `pam`, and `trust`. `ClientAuthentication_hook` allows custom auditing/plugins.
4. **Backend Initialization (`InitPostgres`):** Attaches `PGPROC` to `ProcGlobal`, initializes `relcache`/`catcache`, resolves the target database OID in `pg_database`, and enters `PostgresMain()`'s `for (;;)` command loop.

---

## 9. SQL Query Processing Pipeline

```mermaid
flowchart LR
    SQL["SQL String"] --> LexParse["pg_parse_query() (Flex/Bison)"]
    LexParse -->|RawStmt List| Analyze["parse_analyze_fixedparams()"]
    Analyze -->|Query Tree| Rewrite["pg_rewrite_query() (Views/Rules)"]
    Rewrite -->|Rewritten Query List| Plan["pg_plan_queries() -> standard_planner()"]
    Plan -->|PlannedStmt| Portal["CreatePortal() & PortalStart()"]
    Portal -->|PlanState Tree| Exec["PortalRun() -> ExecutePlan()"]
    Exec -->|TupleTableSlot| Dest["DestReceiver (printtup -> libpq)"]
```

**Diagram Explanation:** Transformation of a SQL string through PostgreSQL's five compilation and execution stages, showing the exact data structure produced at each boundary (`RawStmt` -> `Query` -> `PlannedStmt` -> `PlanState` -> `TupleTableSlot`).

**Verified Call Chain (`exec_simple_query` in `src/backend/tcop/postgres.c:1043`):**
`PostgresMain()` -> `exec_simple_query()` -> `pg_parse_query()` -> `pg_analyze_and_rewrite_fixedparams()` -> `pg_plan_queries()` -> `PortalStart()` -> `PortalRun()` -> `PortalRunSelect()` -> `ExecutorRun()` -> `ExecutePlan()` -> `ExecProcNode()` -> `DestReceiver` (`printtup`).

---

## 10. Query Parser and Semantic Analysis

- **Lexical & Syntactic Analysis (`src/backend/parser/`):** `scan.l` (Flex) tokenizes input; `gram.y` (Bison) builds a raw syntax tree (`List` of `RawStmt` nodes) without consulting the database catalog. This keeps parsing stateless and fast.
- **Parse Analysis (`src/backend/parser/analyze.c`):** `transformStmt()` resolves table/column names against `pg_class` and `pg_attribute`, performs type inference and implicit coercion (`pg_cast`), resolves overloaded operators/functions (`pg_operator`, `pg_proc`), and outputs a `Query` tree.
- **Query Rewriter (`src/backend/rewrite/rewriteHandler.c`):** `QueryRewrite()` expands views (which are stored as `ON SELECT` rules in `pg_rewrite`) and user-defined `CREATE RULE` transformations into the `Query` tree before optimization.

---

## 11. Query Optimizer

PostgreSQL's optimizer (`src/backend/optimizer/`, documented in [`src/backend/optimizer/README`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/optimizer/README)) is a **System R-style bottom-up cost-based optimizer** using dynamic programming.

```mermaid
flowchart TD
    Query["Rewritten Query"] --> SubPlan["subquery_planner()"]
    SubPlan --> Prep["Preprocessing: Pull up sublinks/subqueries, constant folding, EquivalenceClasses"]
    Prep --> QP["query_planner()"]
    QP --> BaseRel["Build RelOptInfo & Access Paths per Base Rel (SeqScan, IndexScan, BitmapScan)"]
    BaseRel --> JoinSearch{"num_rels >= geqo_threshold?"}
    JoinSearch -->|No| DP["Dynamic Programming (join_search_one_level)"]
    JoinSearch -->|Yes| GEQO["Genetic Query Optimizer (geqo_eval)"]
    DP --> Prune["add_path() cost & sort-order pruning"]
    GEQO --> Prune
    Prune --> Upper["grouping_planner() (Agg, Window, Sort, Limit)"]
    Upper --> CreatePlan["create_plan() -> PlannedStmt"]
```

**Diagram Explanation:** Optimizer transformation pipeline inside [`planner.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/optimizer/plan/planner.c).

- **Logical Preprocessing:** `subquery_planner()` (`planner.c:781`) flattens subqueries (`pull_up_subqueries`), converts `IN`/`EXISTS` to semi-joins/anti-joins, performs constant folding (`eval_const_expressions`), and builds `EquivalenceClass`es for transitive equality deduction (`a.x = b.x AND b.x = 5` implies `a.x = 5`).
- **Path Generation & Dynamic Programming:** `query_planner()` builds `RelOptInfo` per base relation and enumerates scan paths (`SeqPath`, `IndexPath`, `BitmapHeapPath`, `TidPath`). `make_one_rel()` (`allpaths.c`) runs bottom-up dynamic programming (`join_search_one_level`), considering left-deep, right-deep, and bushy join trees across Nested Loop, Merge Join, and Hash Join, respecting `SpecialJoinInfo` outer-join legality (`join_is_legal`).
- **Cost & Cardinality Model:** Uses `pg_statistic` (MCVs, histograms, `n_distinct`, extended multivariate statistics in `src/backend/statistics/`) combined with I/O and CPU cost GUCs (`seq_page_cost`, `random_page_cost`, `cpu_tuple_cost`, `cpu_operator_cost`).
- **GEQO:** When the join list exceeds `geqo_threshold` (default 12), `src/backend/optimizer/geqo/` uses a genetic algorithm to avoid $O(3^n)$ DP explosion.

---

## 12. Query Execution Engine

```mermaid
flowchart TD
    Portal["PortalRunSelect()"] --> ExecRun["ExecutorRun() -> ExecutePlan()"]
    ExecRun --> TopNode["ExecProcNode(PlanState Root)"]
    TopNode -->|"pull tuple"| JoinNode["ExecHashJoin / ExecNestLoop"]
    JoinNode -->|"pull outer"| ScanNode["ExecSeqScan / ExecIndexScan"]
    JoinNode -->|"pull inner"| HashNode["ExecHash"]
    TopNode --> Expr["ExecEvalExpr() -> ExecInterpExpr() / LLVM JIT"]
    ScanNode --> Slot["TupleTableSlot"]
```

**Diagram Explanation:** Volcano-style demand-pull execution tree (`execMain.c`, `execProcnode.c`) with flat `ExprEvalStep[]` expression evaluation (`execExprInterp.c` / `llvmjit_expr.c`).

PostgreSQL implements the **Volcano (iterator) demand-pull execution model** (`src/backend/executor/`).

- **Plan vs. PlanState:** `ExecInitNode()` (`execProcnode.c`) constructs a mutable `PlanState` tree mirroring the read-only `Plan` tree (allowing `Plan` trees in `plancache.c` to be shared/reused across executions). Execution-time partition pruning can elide unneeded `Append`/`MergeAppend` subplans during startup.
- **Tuple-at-a-Time Pull:** `ExecutePlan()` (`execMain.c:1715`) loops calling `ExecProcNode(planstate)` until a `NULL` or empty `TupleTableSlot` is returned. Each operator pulls tuples from its child `PlanState` nodes on demand.
- **Flat Expression Evaluation (`execExpr.c` / `execExprInterp.c`):** Rather than recursively walking AST `Expr` nodes per row, `ExecInitExpr()` compiles expression trees into a flat, linear array of `ExprEvalStep` opcodes (`ExprState->steps[]`), including `EEOP_*_FETCHSOME` tuple deforming steps and jump offsets for `AND`/`OR`/`CASE`. This is executed by `ExecInterpExpr()` (computed-goto threaded dispatch) or compiled to native machine code via **LLVM JIT** (`src/backend/jit/llvm/llvmjit_expr.c`, `llvmjit_deform.c`) when estimated cost exceeds `jit_above_cost`.

---

## 13. Storage Architecture

PostgreSQL abstracts physical storage behind two layers: **Table Access Methods (`TableAmRoutine`)** and the **Storage Manager (`smgr` / `md.c`)**.

- **Files & Forks:** Each relation is identified by a `RelFileLocator` (`spcOid`, `dbOid`, `relNumber`) and split into 1 GiB OS file segments (`md.c`) across multiple forks:
  - Main fork (`_main` / no suffix): Heap or index data.
  - Free Space Map (`_fsm`): Approximate free bytes per page, organized as a 3-level tree of 8 KiB pages.
  - Visibility Map (`_vm`): 2 bits per heap page (`all-visible`, `all-frozen`), enabling Index-Only Scans and skipping clean pages during `VACUUM`.
- **TOAST (The Oversized-Attribute Storage Technique):** Because heap tuples cannot span 8 KiB pages, attributes exceeding ~2 KiB are compressed (pglz or LZ4) and/or chunked out-of-line into a companion `pg_toast` table (`tuptoaster.c`).

```mermaid
flowchart LR
    AM["Heap / Index AM"] --> BufMgr["Buffer Manager (bufmgr.c)"]
    BufMgr -->|Cache Hit| Shmem["Shared Buffers (8 KiB)"]
    BufMgr -->|Cache Miss| AIO["AIO & Read Stream (aio/, read_stream.c)"]
    AIO --> SMGR["smgr / md.c (1 GiB Segments)"]
    SMGR --> OS["OS Page Cache / Direct I/O (io_uring / worker / sync)"]
    OS --> Disk["NVMe / SSD / HDD"]
```

**Diagram Explanation:** Storage I/O hierarchy showing how `bufmgr.c` integrates with the `read_stream.c` and `aio/` subsystem (`method_io_uring.c`, `method_worker.c`, `method_sync.c`) above `smgr`/`md.c`.

---

## 14. Data Layout and Physical Storage

```mermaid
flowchart LR
    Hdr["PageHeaderData (24B: pd_lsn, pd_lower, pd_upper)"] --> LP["ItemIdData Line Pointers (grow down)"]
    LP -.-> Free["Free Space"]
    Free -.-> Tuples["HeapTupleHeaderData (23B: xmin, xmax, ctid, infomask) + Payload (grow up)"]
```

**Diagram Explanation:** 8 KiB slotted page layout (`src/include/storage/bufpage.h` and `src/include/access/htup_details.h`).

PostgreSQL stores data in **row-oriented slotted 8 KiB pages** (`BLCKSZ = 8192`, `src/include/storage/bufpage.h`):

- **Page Layout:**
  - `PageHeaderData` (24 bytes): `pd_lsn` (last WAL LSN that modified the page, used for recovery & torn-page detection), `pd_checksum`, `pd_flags`, `pd_lower`, `pd_upper`, `pd_special`, `pd_prune_xid`.
  - Line pointers (`ItemIdData`, 4 bytes each) grow downward from `pd_lower`; tuple payloads grow upward from `pd_upper`. Indirection via line pointers allows `VACUUM` or HOT pruning to defragment a page without updating index pointers (`CTID = (BlockNumber, OffsetNumber)`).
- **Heap Tuple Layout (`HeapTupleHeaderData` in `src/include/access/htup_details.h:167`):**
  - 23-byte fixed header: `t_xmin` (4B), `t_xmax` (4B), `t_cid`/`t_xvac` (4B), `t_ctid` (6B), `t_infomask2` (2B), `t_infomask` (2B), `t_hoff` (1B), followed by `t_bits` (NULL bitmap) and aligned column values.
  - **Architectural Consequence:** Every single row carries at least 23 bytes of MVCC metadata overhead, making narrow OLAP tables significantly larger on disk than columnar engines.

---

## 15. Indexing and Access Methods

```mermaid
flowchart TD
    Root["B-tree Meta/Root Page (_bt_search)"] -->|"bt_binsrch + right-link check"| Internal["Internal Page"]
    Internal -->|"descend"| Leaf["Leaf Page (CTIDs)"]
    Leaf -->|"Index-Only Scan + VM all-visible?"| Result["Return Index Tuple"]
    Leaf -->|"Not all-visible"| HeapFetch["ReadBufferExtended(Heap Page)"]
    HeapFetch -->|"HeapTupleSatisfiesMVCC"| Result
```

**Diagram Explanation:** Lehman-Yao B-link tree lookup (`_bt_search` in `nbtsearch.c:102`) with Visibility Map (`_vm`) fast-path for Index-Only Scans.

PostgreSQL's `pg_am` catalog supports multiple pluggable Index Access Methods (`IndexAmRoutine`):

- **B-tree (`src/backend/access/nbtree/`):** Lehman-Yao B-link tree with high keys and right-sibling pointers, enabling concurrent splits without holding parent latches (`_bt_search` in `nbtsearch.c:102`). Supports deduplication, bottom-up index deletion, and Index-Only Scans via the Visibility Map.
- **Hash (`src/backend/access/hash/`):** On-disk linear hashing (crash-safe via WAL since PG 10).
- **GiST (`src/backend/access/gist/`):** Generalized Search Tree for geometric, range, and full-text (`tsvector`) data (`gistdoinsert` in `gist.c:639`).
- **SP-GiST:** Space-partitioned GiST (quadtrees, k-d trees, radix trees).
- **GIN (`src/backend/access/gin/`):** Generalized Inverted Index for multi-valued columns (`JSONB`, arrays, `tsvector`) with a pending list for fast-update batching (`gininsert.c:874`).
- **BRIN (`src/backend/access/brin/`):** Block Range Index storing min/max summaries per 128-page range—tiny footprint for append-only time-series data.

---

## 16. Transaction Management

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> ActiveVirtual: BEGIN (VirtualXID only)
    ActiveVirtual --> ActiveXID: First Write (GetNewTransactionId)
    ActiveXID --> Prepared: PREPARE TRANSACTION (2PC)
    ActiveXID --> Committed: COMMIT (WAL + CLOG)
    ActiveXID --> Aborted: ROLLBACK (CLOG Aborted)
    Prepared --> Committed: COMMIT PREPARED
    Prepared --> Aborted: ROLLBACK PREPARED
    Committed --> [*]
    Aborted --> [*]
```

**Diagram Explanation:** PostgreSQL transaction lifecycle showing lazy `XID` assignment (`varsup.c`) and `CLOG` (`pg_xact`) state transitions.

- **Transaction IDs (`XID`):** 32-bit unsigned integers (`TransactionId`, wrapped modulo $2^{32}$, with $2^{31}$ active horizon), assigned lazily only when a transaction performs its first write (`GetNewTransactionId` in `varsup.c`). Read-only transactions use `VirtualTransactionId` (`vxid`), avoiding XID consumption and `clog` writes.
- **Commit Status (`pg_xact` / `CLOG`):** A 2-bit-per-XID SLRU array (`clog.c`) recording `IN_PROGRESS`, `COMMITTED`, `ABORTED`, or `SUB_COMMITTED`.
- **Subtransactions:** Savepoints (`SAVEPOINT`) allocate sub-XIDs tracked in `pg_subtrans`; exceeding 64 sub-XIDs per backend spills into `pg_subtrans` SLRU, which can cause contention on high-concurrency workloads.
- **Two-Phase Commit (`2PC`):** Supported via `PREPARE TRANSACTION` / `COMMIT PREPARED`, persisting state in `pg_twophase`.

---

## 17. MVCC and Concurrency Control

PostgreSQL uses **Snapshot Isolation (SI)** by default (`READ COMMITTED` takes a fresh snapshot per statement; `REPEATABLE READ` takes one snapshot per transaction) and **Serializable Snapshot Isolation (SSI)** for `SERIALIZABLE`.

```mermaid
sequenceDiagram
    participant T1 as Txn 1 (XID 101)
    participant Heap as Heap Page (Tuple v1: xmin=100, xmax=0)
    participant T2 as Txn 2 (XID 102, Repeatable Read)
    T2->>Heap: SELECT (Snapshot: xmax=102, active=[101])
    Heap-->>T2: Sees v1 (xmin=100 committed, xmax=0)
    T1->>Heap: UPDATE -> sets v1.xmax=101, inserts v2 (xmin=101, xmax=0)
    T2->>Heap: SELECT again (same snapshot)
    Heap-->>T2: v1.xmax=101 is active in snapshot -> Sees v1; v2.xmin=101 -> Ignores v2
    T1->>T1: COMMIT (marks 101 COMMITTED in CLOG)
    T2->>Heap: SELECT again (same snapshot)
    Heap-->>T2: 101 >= snapshot.xmax -> Still sees v1!
```

**Diagram Explanation:** Concrete two-transaction MVCC interaction. PostgreSQL never overwrites `v1` in place; `T1` marks `v1.xmax = 101` and appends `v2` (`xmin = 101`). `HeapTupleSatisfiesMVCC()` (`src/backend/access/heap/heapam_visibility.c:939`) evaluates visibility against `T2`'s `SnapshotData` (`xmin`, `xmax`, `xip[]`).

- **Hint Bits:** To avoid repeated `CLOG` lookups, the first reader that sees `xmin` or `xmax` committed/aborted sets `HEAP_XMIN_COMMITTED` or `HEAP_XMAX_COMMITTED` directly in `t_infomask` (dirtying the page!).
- **HOT (Heap-Only Tuples):** If an `UPDATE` does not modify any indexed column and space exists on the same 8 KiB page, `heap_update()` sets `HEAP_HOT_UPDATED` and `HEAP_ONLY_TUPLE`, chaining `v1 -> v2` via `t_ctid` without inserting new index entries.
- **VACUUM & Freezing (`src/backend/access/heap/vacuumlazy.c`):** Because old versions accumulate in heap pages, `lazy_scan_heap()` removes dead tuples, prunes HOT chains (`heap_page_prune`), removes dead index entries, updates `_fsm`/`_vm`, and **freezes** old XIDs (`HEAP_XMIN_FROZEN`) to prevent 32-bit XID wraparound.

---

## 18. Locking and Deadlock Management

PostgreSQL separates locking into three tiers (`src/backend/storage/lmgr/`):

1. **Spinlocks (`s_lock.h`):** Short-lived (nanoseconds) atomic test-and-set / TAS loops protecting single structs.
2. **Lightweight Locks (`lwlock.c`):** Shared/exclusive locks protecting shared memory structures (buffer headers, `ProcArrayLock`, `WALInsertLock`, lock hash partitions).
3. **Heavyweight Locks (`lock.c`, `LockAcquireExtended`):** Lock tables in shared memory partitioned into 16 hash buckets (`NUM_LOCK_PARTITIONS`) covering relations (8 lock modes from `AccessShareLock` to `AccessExclusiveLock`), pages, tuples, and `transactionid`s (row-level locks are stored in `t_xmax` + `t_infomask` on the tuple itself, not in shared memory, avoiding lock-table exhaustion!).
- **Deadlock Detection (`src/backend/storage/lmgr/deadlock.c`):** If a backend waits longer than `deadlock_timeout` (default 1s), `DeadLockCheck()` runs `DeadLockCheckRecurse()` over the wait-for graph and aborts the waiting transaction if a cycle exists.
- **Serializable SSI (`predicate.c`):** Tracks SIREAD predicate locks on tuples/pages/relations in `PredicateLockShmemCallbacks` to detect dangerous read-write anti-dependency cycles (`rw`-conflicts).

---

## 19. Write Path and Durability

```mermaid
flowchart LR
    Exec["Executor (ModifyTable)"] --> Heap["heap_insert / heap_update"]
    Heap --> Buf["Pin & Lock Shared Buffer (EXCLUSIVE)"]
    Buf --> Modify["Modify Page in Shared Buffers"]
    Modify --> WALIns["XLogInsert() -> Copy into WAL Buffers"]
    WALIns --> SetLSN["PageSetLSN(page, EndPos)"]
    SetLSN --> Commit["RecordTransactionCommit()"]
    Commit --> Flush["XLogFlush(lsn) -> write() + fsync()/fdatasync()"]
    Flush --> BgFlush["Later: BgWriter / Checkpointer flushes dirty data pages"]
```

**Diagram Explanation:** Write-Ahead Logging protocol in PostgreSQL (`heapam.c` -> `xloginsert.c` -> `xlog.c`). The WAL record must reach durable storage (`XLogFlush`) before the transaction returns commit success *and* before the dirty data page can be evicted to disk (WAL rule).

- **Full-Page Writes (`full_page_writes = on`):** Because PostgreSQL pages are 8 KiB while OS/disk sectors are 512 B or 4 KiB, a crash during a data page write can leave a **torn page**. The first WAL modification to a page after a checkpoint logs the entire 8 KiB page image (`FPI`) so recovery can overwrite any torn block.
- **Group Commit:** Multiple concurrent committing backends wait in `XLogFlush()`; the leader flushes all WAL up to the latest LSN in a single `fsync()`, amortizing disk sync latency.

---

## 20. Logging and Crash Recovery

```mermaid
flowchart TD
    Crash["Unclean Shutdown / Crash"] --> Ctrl["Read pg_control (RedoRecPtr)"]
    Ctrl --> Scan["StartupXLOG() scans pg_wal sequentially"]
    Scan --> FPI{"Full-Page Image?"}
    FPI -->|Yes| Restore["Overwrite 8 KiB page (fixes torn pages)"]
    FPI -->|No| CheckLSN{"page.pd_lsn < record.lsn?"}
    CheckLSN -->|Yes| Apply["Rmgr Redo Callback"]
    CheckLSN -->|No| Skip["Skip (already on disk)"]
    Restore --> Next["Next WAL Record"]
    Apply --> Next
    Skip --> Next
    Next -->|End of WAL| Ready["EndOfRecovery Checkpoint -> Accept Connections"]
```

**Diagram Explanation:** ARIES-style physical redo recovery in `StartupXLOG()` (`src/backend/access/transam/xlog.c`).

- **Checkpointing (`CreateCheckPoint` in `xlog.c`):** Periodically writes all dirty `shared_buffers` to disk, calls `fsync()` on data files, and writes a `CHECKPOINT` WAL record (`RedoRecPtr`) to bound recovery time.
- **Crash Recovery (`StartupXLOG` in `xlog.c`):**
  1. Reads `pg_control` to locate the last `CHECKPOINT` record's `RedoRecPtr`.
  2. Replays WAL records sequentially forward from `RedoRecPtr` (physical redo at the page/block level via Resource Managers `rmgrlist.h`), restoring FPIs and applying idempotent page deltas (`page->pd_lsn < record_lsn`).
  3. Any transactions without a `COMMIT` WAL record are left uncommitted in `CLOG`—because MVCC keeps old versions in the heap and never overwrites in place, **no undo pass is needed**!
  4. **Crash Scenarios:** Crash *before* WAL commit record -> txn invisible (`CLOG` remains `IN_PROGRESS`); crash *after* WAL commit flush but *before* data page flush -> `StartupXLOG` replays WAL to reconstruct the dirty page; crash *during* checkpoint -> recovery starts from the *previous* completed checkpoint.

---

## 21. Memory Management

```mermaid
flowchart TD
    Top["TopMemoryContext (Process Lifetime)"] --> Cache["CacheMemoryContext (relcache / catcache)"]
    Top --> TopTxn["TopTransactionContext"]
    TopTxn --> Portal["PortalMemoryContext"]
    Portal --> EState["ExecutorState (Per-Query)"]
    EState --> Expr["ExprContext (Reset per Tuple!)"]
```

**Diagram Explanation:** Hierarchical `MemoryContext` tree (`src/backend/utils/mmgr/mcxt.c`) enabling $O(1)$ bulk deallocation at tuple, query, and transaction boundaries.

PostgreSQL avoids raw `malloc`/`free` in query processing, instead using a hierarchical **MemoryContext** allocator (`src/backend/utils/mmgr/mcxt.c`):

- **Context Tree:** Every allocation (`palloc`) belongs to a `MemoryContext` (`TopMemoryContext`, `PostmasterContext`, `CacheMemoryContext`, `TopTransactionContext`, `ExecutorState`, `ExprContext`). Resetting or deleting a parent context (`MemoryContextReset` / `MemoryContextDelete`) frees an entire subtree in $O(1)$ without tracking individual pointers, eliminating per-row memory leaks.
- **Specialized Allocators:**
  - `AllocSet` (`aset.c`): Power-of-2 freelist buckets up to 8 KiB; default general-purpose allocator.
  - `Generation` (`generation.c`): FIFO-oriented allocator for reorder buffers in logical decoding (`reorderbuffer.c`).
  - `Slab` (`slab.c`): Fixed-size object pool with zero internal fragmentation.
  - `Bump` (`bump.c`): Append-only bump-pointer allocator for immutable/short-lived allocations (e.g., tuplesort).
- **Query Memory Bounds:** `work_mem` limits per-operator (Sort, HashAggregate, HashJoin) private memory before spilling to temporary files (`tuplestore.c` / `tuplesort.c`); `maintenance_work_mem` bounds `VACUUM` and `CREATE INDEX`.
- **Dynamic Shared Area (`dsa.c`):** Shared-memory allocator built on DSM segments for parallel query hash tables and bitmaps.

---

## 22. Buffer and Cache Architecture

```mermaid
flowchart LR
    Req["ReadBufferExtended(rel, fork, blk)"] --> Hash["BufTableLookup(BufferTag)"]
    Hash -->|Hit| Pin["PinBuffer & Return Buffer"]
    Hash -->|Miss| Victim["StrategyGetBuffer() (Clock Sweep / Ring Buffer)"]
    Victim --> Dirty{"Buffer Dirty?"}
    Dirty -->|Yes| Flush["FlushPage (Wait for WAL LSN <= pd_lsn)"]
    Dirty -->|No| Read["smgrread / AIO Read into Shared Buffer"]
    Flush --> Read
    Read --> Pin
```

**Diagram Explanation:** Buffer lookup, clock-sweep eviction (`StrategyGetBuffer` in `freelist.c:184`), WAL-before-data enforcement, and ring-buffer (`BufferAccessStrategy`) isolation for bulk scans/VACUUM.

- **Shared Buffers (`bufmgr.c`, `freelist.c`):** Fixed array of 8 KiB buffer descriptors (`BufferDesc`) indexed by a partitioned hash table (`BufTable`). Eviction uses a **Clock-Sweep** algorithm (`usage_count` capped at 5).
- **Double Buffering:** Historically, `shared_buffers` (~25% of RAM) sits above the OS page cache. `io_method = io_uring` / `direct` (`src/backend/storage/aio/`) now enables bypassing OS page cache for data/WAL I/O.

---

## 23. Parallelism and Scheduling

PostgreSQL implements **intra-query multi-process parallelism** (`src/backend/executor/execParallel.c`):

```mermaid
flowchart TB
    Leader["Leader Backend (Gather / Gather Merge)"]
    DSM["Dynamic Shared Memory (DSM + shm_toc + DSA)"]
    W1["Parallel Worker 1"]
    W2["Parallel Worker 2"]
    W3["Parallel Worker 3"]
    W1 -->|shm_mq tuple queue| Leader
    W2 -->|shm_mq tuple queue| Leader
    W3 -->|shm_mq tuple queue| Leader
    Leader <--> DSM
    W1 <--> DSM
    W2 <--> DSM
    W3 <--> DSM
```

**Diagram Explanation:** Parallel query execution architecture (`ExecInitParallelPlan` in `execParallel.c:671`). The leader spawns background workers (`max_parallel_workers_per_gather`), shares a `PlannedStmt`, `Snapshot`, and `DSA` via Dynamic Shared Memory (`dsm`), and collects tuples through lock-free shared-memory message queues (`shm_mq`).

- **Parallel Operators:** Parallel SeqScan (shared block counter), Parallel Index/Bitmap Scan, Parallel Hash Join (shared `ParallelHashJoin` table in DSA), Parallel Aggregate (partial + finalize).
- **Overhead & Limits:** Forking/attaching DSM workers and serializing tuples over `shm_mq` adds startup/IPC overhead; parallel plans are avoided for small tables (`min_parallel_table_scan_size`) and inside `SERIALIZABLE` or write-modifying subplans.

---

## 24. CPU and Hardware Optimizations

- **Expression & Tuple Deforming JIT (`src/backend/jit/llvm/`):** `llvmjit_expr.c` and `llvmjit_deform.c` compile `ExprEvalStep` arrays and `slot_getsomeattrs()` tuple-deforming loops into native machine code, eliminating interpreter dispatch and indirect function calls (`fcinfo`).
- **SIMD & Checksums:** Uses hardware CRC32C instructions (SSE4.2 / ARMv8 CRC) for WAL record checksums (`pg_crc32c_sse42.c`, `pg_crc32c_armv8.c`) and SIMD-accelerated string/JSON scanning where supported.
- **Cache Locality:** `HeapTupleSatisfiesMVCCBatch()` (`heapam_visibility.c:1692`) batches visibility checks across a page to improve instruction-cache locality.

---

## 25. Scalability

- **Vertical Scalability:** Scales well up to ~64–128 cores with partitioned LWLock/BufTable arrays and lock-free `ProcArray` snapshots (optimized in PG 14+ via `GetSnapshotData` lockless/cache-friendly `ProcGlobal` arrays). However, `max_connections` scaling is bounded by process-per-connection context-switching, local `relcache` memory duplication, and `ProcArray` scan overhead without a connection pooler.
- **Horizontal Scalability:**
  - **Native:** Declarative Partitioning (`src/backend/partitioning/`), Read Replicas via Streaming Replication (`Hot Standby`), and Foreign Data Wrappers (`postgres_fdw` with join/aggregate pushdown).
  - **External Ecosystem:** Multi-master/distributed sharding is NOT native; requires external systems such as Citus, Patroni/pgpool, or distributed PG forks.

---

## 26. Replication

```mermaid
flowchart LR
    Primary["Primary: XLogInsert -> WAL Buffers -> WAL Disk"]
    WalSnd["walsender Process"]
    WalRcv["walreceiver Process (Standby)"]
    Startup["Standby Startup Process (StartupXLOG)"]
    LogDec["Logical Decoding (decode.c + reorderbuffer.c)"]
    Sub["Logical Subscriber (worker.c)"]
    Primary --> WalSnd
    WalSnd -->|Physical WAL Stream| WalRcv
    WalRcv --> Startup
    Primary --> LogDec
    LogDec -->|pgoutput protocol| Sub
```

**Diagram Explanation:** Physical streaming replication (`walsender.c` -> `walreceiver.c` -> `StartupXLOG`) vs. Logical replication (`decode.c` -> `reorderbuffer.c` -> `worker.c`).

- **Physical Replication:** Streams raw WAL bytes block-for-block; supports `synchronous_commit` levels (`on`, `remote_write`, `remote_apply`, `local`, `off`).
- **Logical Replication:** Decodes WAL records into committed transaction changes via `ReorderBuffer` (`reorderbuffer.c`), streaming row-level `INSERT`/`UPDATE`/`DELETE` (and sequence values in PG 19+) to subscribers.

---

## 27. High Availability and Fault Tolerance

- **Native:** Streaming replication with replication slots (preventing premature WAL recycling), `pg_rewind` (re-syncing a diverged former primary without a full base backup), and `synchronous_standby_names` quorum commit.
- **External:** Automatic leader election, consensus (etcd/Consul/Raft), and VIP/DNS failover are NOT built into core PostgreSQL; production HA relies on orchestrators like **Patroni** or **repmgr**.

---

## 28. Backup and Restore

```mermaid
flowchart LR
    Base["pg_basebackup (BASE_BACKUP via walsender)"] --> Full["Full / Incremental Physical Backup"]
    Arch["archive_command / pg_archivecleanup"] --> WALArch["Continuous WAL Archive"]
    Full --> PITR["Point-in-Time Recovery (recovery_target_time / LSN)"]
    WALArch --> PITR
    Dump["pg_dump / pg_restore"] --> Logical["Consistent MVCC Snapshot Logical Export"]
```

**Diagram Explanation:** Physical PITR backup (`pg_basebackup` + WAL archiving + PG 17+ `pg_combinebackup` incremental backups via `WalSummarizer`) vs. logical `pg_dump` snapshots.

---

## 29. OLTP and OLAP Workload Characteristics

- **OLTP Strengths:** Point lookups via B-tree, high-concurrency row-level updates (especially HOT updates), fast `O(1)` transaction aborts, and strong ACID/SSI guarantees.
- **OLAP Limitations:** 23-byte per-tuple header overhead, row-oriented 8 KiB page I/O (reading unused columns), Volcano tuple-at-a-time executor overhead (mitigated partially by LLVM JIT and Parallel Query), and absence of native vectorized SIMD execution or columnar compression.

---

## 30. Advanced Optimizations

| Layer | Bottleneck | Optimization | Implementation | Trade-offs |
|---|---|---|---|---|
| **Storage/I/O** | Synchronous `pread()`/`pwrite()` & double buffering | Asynchronous & Direct I/O (`io_uring` / workers) + `read_stream` | [`src/backend/storage/aio/`](https://github.com/postgres/postgres/tree/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/storage/aio), `read_stream.c` | Requires larger `shared_buffers` when Direct I/O is enabled |
| **MVCC/Heap** | Index write amplification on non-indexed column `UPDATE`s | Heap-Only Tuples (HOT) & inline page pruning | [`heapam.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/access/heap/heapam.c) (`heap_update`) | Requires free space on the same 8 KiB page (`fillfactor < 100`) |
| **Index** | Heap fetches during index scans | Index-Only Scans via Visibility Map (`_vm`) | `nodeIndexonlyscan.c`, `visibilitymap.c` | Falls back to heap fetch for recently modified pages |
| **Executor** | Recursive AST expression interpretation overhead | Flat `ExprEvalStep[]` bytecode + LLVM JIT | `execExprInterp.c`, [`src/backend/jit/llvm/`](https://github.com/postgres/postgres/tree/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/jit/llvm) | JIT compilation latency hurts short OLTP queries |
| **WAL** | Per-commit `fsync()` latency | Group Commit (`XLogFlush` leader-follower batching) | [`xlog.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/access/transam/xlog.c) | Slight latency variance for individual commits |

---

## 31. Extensibility and Plugin Architecture

PostgreSQL is uniquely extensible via shared libraries (`.so`/`.dll`) loaded via `shared_preload_libraries` or `CREATE EXTENSION`:
- **Catalog-Driven:** Custom types, operators, functions, aggregates, procedural languages (PL/pgSQL, PL/Python, PL/v8).
- **Hook Architecture:** Global function pointers (`planner_hook`, `ExecutorRun_hook`, `ClientAuthentication_hook`, `shmem_startup_hook`, `ProcessUtility_hook`).
- **Storage & Access Plugins:** `TableAmRoutine` (custom table storage), `IndexAmRoutine` (custom indexes like `pgvector` HNSW/IVFFlat), `FdwRoutine` (Foreign Data Wrappers).

---

## 32. Security Architecture

- **Trust Boundary:** `postmaster` refuses to run as `root` (`check_root()` in `main.c`). Network trust is gated by `pg_hba.conf` + TLS (`ssl = on`) + SCRAM-SHA-256 / client certificates (`auth.c`).
- **Authorization:** Role-based access control (`pg_authid`), object privileges (`GRANT`/`REVOKE`), and **Row-Level Security (RLS)** policies injected as security-barrier `quals` during rewrite/planning (`rowsecurity.c`).
- **Extension Risk:** C extensions execute directly inside the backend process address space; untrusted extensions require superuser privileges.

---

## 33. Observability and Performance Diagnostics

- **Execution Plans:** `EXPLAIN (ANALYZE, BUFFERS, WAL, SERIALIZE)` instruments actual per-node timing, row counts, buffer hits/reads, and WAL bytes generated (`explain.c`, `instrument.c`).
- **System Views:** Cumulative statistics collector (`pg_stat_activity`, `pg_stat_statements`, `pg_stat_io`, `pg_stat_wal`, and PG 19 additions `pg_stat_lock`, `pg_stat_recovery`, `pg_stat_autovacuum_scores`) backed by shared memory (`StatsShmemCallbacks`).
- **Wait Events:** Every blocking sleep in `LWLock`, `Lock`, `BufferPin`, or `IO` reports a structured `WaitEvent` visible in `pg_stat_activity`.

---

## 34–37. Historical Architectural Decisions, Problems, Responses, and Trade-offs

| Dimension | Decision 1: Process-per-Connection | Decision 2: In-Heap MVCC (No Undo Log) | Decision 3: 32-bit Transaction IDs (`XID`) |
|---|---|---|---|
| **Original Decision** | Fork a new OS process per client connection (`BackendStartup`). | Store all tuple versions in heap pages (`xmin`/`xmax`). | Use 32-bit `TransactionId` in 23-byte tuple header. |
| **Historical Context** | 1986–1996 Unix workstations; pthreads were non-portable. | 1999 (v6.5) replacing table locks; 2001 (v7.1) WAL replaced time-travel. | Minimizing tuple header size on 32-bit CPUs with small RAM. |
| **Original Benefit** | Fault isolation per session; simple local memory (`MemoryContext`). | `O(1)` instant rollback; no undo-log reconstruction on reads. | Compact 4-byte `xmin`/`xmax`; fast comparisons. |
| **Emerging Limitation** | High memory/context-switch overhead at 1,000+ connections; no cross-session plan cache. | **Table & index bloat**, write amplification (every update copies full row + updates indexes), `VACUUM` tuning burden. | **XID Wraparound** after 2 billion transactions; aggressive anti-wraparound `VACUUM` freezes. |
| **Engineering Response** | `ProcArray` lockless snapshot scaling; external poolers (PgBouncer); ongoing community discussions on multi-threading. | HOT updates (8.3), Autovacuum (8.1), Visibility Map (8.4), bottom-up index deletion (14), `VACUUM` parallelization. | Freeze maps in `_vm` (9.6), 64-bit `FullTransactionId` internally, `vacuum_failsafe_age` (14). |
| **Remaining Trade-off** | Still requires external pooler for thousands of connections. | Write-heavy workloads (e.g., Uber's 2016 PG-to-MySQL migration) suffer index write amplification. | On-disk tuple header remains 32-bit `XID` for backward `pg_upgrade` compatibility. |

---

## 38. Lessons for Database Architects

1. **MVCC placement is a foundational commitment:** In-heap MVCC optimizes for fast aborts and clean reads but shifts permanent complexity onto garbage collection (`VACUUM`) and index maintenance.
2. **Process vs. Thread boundaries shape the ecosystem:** Process isolation simplifies crash safety and C-extension development, but forces external connection pooling and makes shared caches (like global plan caches) harder to build.
3. **Extensibility compounds over decades:** Clean `pg_am`, `TableAmRoutine`, and `FdwRoutine` abstractions allowed PostgreSQL to absorb JSONB, full-text search, geospatial (PostGIS), and vector AI search (`pgvector`) without forking the core engine.

---

## 39. Complete End-to-End System Orchestration

```mermaid
sequenceDiagram
    participant Client
    participant Postmaster
    participant Backend
    participant Planner
    participant Executor
    participant BufMgr
    participant WAL
    Client->>Postmaster: TCP Connect + StartupMessage
    Postmaster->>Backend: BackendStartup() -> fork()
    Backend->>Client: SCRAM-SHA-256 Auth -> ReadyForQuery
    Client->>Backend: Query ('Q': UPDATE t SET v=1 WHERE id=5)
    Backend->>Planner: pg_parse_query -> analyze/rewrite -> standard_planner
    Planner-->>Backend: PlannedStmt (ModifyTable -> IndexScan)
    Backend->>Executor: PortalRun -> ExecutePlan -> ExecProcNode
    Executor->>BufMgr: IndexScan + ReadBufferExtended(heap page)
    BufMgr-->>Executor: Shared Buffer Page
    Executor->>WAL: heap_update() -> XLogInsert() -> PageSetLSN()
    Backend->>WAL: RecordTransactionCommit() -> XLogFlush()
    WAL-->>Backend: fsync() complete
    Backend->>Client: CommandComplete + ReadyForQuery
```

**Diagram Explanation:** Complete end-to-end orchestration of an `UPDATE` statement from TCP connection through `Postmaster`, `Backend`, `Planner`, `Executor`, `BufMgr`, and durable `WAL` flush.

---

## 40. Conclusion: The Complete Architectural Picture

### A. Architectural Identity
PostgreSQL is an extensible, catalog-driven, multi-process object-relational database system. Its defining identity lies in three interlocking choices: (1) OS process-per-connection isolation coordinated via a single shared memory segment (`ipci.c`), (2) catalog-driven extensibility where types, operators, indexes, and table storage engines are resolved dynamically rather than hardcoded, and (3) append-only in-heap MVCC paired with physical Write-Ahead Logging (WAL). Unlike engines designed purely for embedded analytics or pluggable-storage OLTP, PostgreSQL treats extensibility and transactional correctness as co-equal first principles.

### B. System Orchestration
When a PostgreSQL instance starts, `main()` (`src/backend/main/main.c`) dispatches to `PostmasterMain()`, which registers all shared-memory subsystems via `RegisterBuiltinShmemCallbacks()` (`src/include/storage/subsystemlist.h`), allocates the shared memory segment (`CreateSharedMemoryAndSemaphores()`), spawns background daemons (Checkpointer, BgWriter, WalWriter, Autovacuum), and enters `ServerLoop()`. Each incoming TCP/Unix connection triggers `BackendStartup()`, forking a dedicated `postgres` backend process that authenticates via `pg_hba.conf` (`ClientAuthentication()`), attaches to `ProcGlobal`, and enters `PostgresMain()`. Every SQL query traverses Flex/Bison parsing (`pg_parse_query()`), catalog-bound parse analysis and rule/view rewriting (`pg_analyze_and_rewrite_fixedparams()`), System R-style cost-based planning (`standard_planner()`), and Volcano-style execution (`ExecutePlan()`) over shared 8 KiB buffers (`ReadBufferExtended()`), with every mutation protected by `XLogInsert()` and `XLogFlush()`.

### C. Internal Component Relationships
The parser, optimizer, executor, storage, memory, transaction, index, WAL, and network subsystems form a tightly coupled yet cleanly layered pipeline:
- **Parser & Catalogs:** The parser produces raw `RawStmt` trees without touching disk; `analyze.c` and `rewriteHandler.c` bind names and expand views using `catcache`/`relcache`.
- **Optimizer & Statistics:** `planner.c` consumes `Query` trees and `pg_statistic` histograms/MCVs to evaluate `Path` costs and emit read-only `PlannedStmt` trees.
- **Executor & MemoryContexts:** `execMain.c` builds a mutable `PlanState` tree inside query-scoped `MemoryContext`s (`mcxt.c`), compiling expressions into flat `ExprEvalStep[]` arrays (`execExpr.c`) or LLVM native code (`llvmjit_expr.c`).
- **Storage, MVCC & WAL:** The executor calls `TableAmRoutine` (`heapam.c`) and `IndexAmRoutine` (`nbtree`, `gin`, `gist`), which pin 8 KiB pages in `bufmgr.c`, check tuple visibility via `HeapTupleSatisfiesMVCC()` against `ProcArray` snapshots and `CLOG` (`pg_xact`), and record physical page deltas + Full-Page Images via `xloginsert.c` before dirty pages can ever be evicted.

### D. Architectural Strengths
1. **Unmatched Extensibility:** Because the parser, planner, and executor consult `pg_type`, `pg_proc`, `pg_am`, and `TableAmRoutine` dynamically, third-party extensions (PostGIS, Citus, pgvector, TimescaleDB) integrate as first-class citizens with full planner cost modeling and WAL durability.
2. **Instant Rollbacks and Zero Undo Reconstruction:** In-heap MVCC means aborted transactions leave no rollback work—readers simply see `CLOG` status as aborted and ignore the tuple.
3. **Strict Crash Safety:** Physical WAL with Full-Page Writes (`full_page_writes`) guarantees recovery from torn 8 KiB pages after power loss without needing double-write buffers.
4. **Rich Query Optimization:** Dynamic programming join enumeration, `EquivalenceClass` transitive deduction, multivariate statistics, and parallel query plans handle complex relational queries far better than simple rule-based planners.

### E. Architectural Weaknesses
1. **Process-per-Connection Overhead:** Each idle connection consumes several megabytes of private backend memory (`relcache`/`catcache`) and adds OS scheduling and `ProcArray` overhead, requiring external poolers (PgBouncer) at high concurrency.
2. **Write Amplification & Bloat:** Updating a single non-HOT column creates a new full-row heap version and inserts new entries into *every* index on the table, creating bloat and `VACUUM` I/O pressure.
3. **32-bit XID Wraparound:** The 4-byte `xmin`/`xmax` header forces periodic cluster-wide freezing (`VACUUM FREEZE`) to prevent transaction ID wraparound.
4. **Row-Oriented Volcano Execution:** 23-byte per-tuple headers and tuple-at-a-time pull loops limit raw OLAP scan throughput compared to columnar vectorized engines.

### F. Historical Consequences
Berkeley's 1986 decision to prioritize extensibility and avoid an undo log (originally via no-overwrite time-travel, later adapted to in-heap MVCC + WAL in 1999–2001) dictated PostgreSQL's entire subsequent engineering trajectory: `VACUUM`, Autovacuum, Visibility Maps, HOT updates, and bottom-up index deletion were all invented to manage the consequences of storing dead tuple versions inside heap pages. Similarly, the 1980s Unix `fork()` model forced later innovations like Dynamic Shared Memory (`dsm`), `dsa.c`, and lockless `ProcArray` snapshot reads to scale across modern multi-core servers.

### G. Performance Characteristics
PostgreSQL excels at mixed OLTP workloads, complex joins, rich indexing (GIN/GiST/BRIN/B-tree), and moderate-scale analytical queries enhanced by parallel workers and LLVM JIT. It faces bottlenecks under massive update-heavy workloads on wide tables with many indexes (index write amplification), extreme connection counts without pooling, and multi-terabyte pure OLAP scans where row-oriented 8 KiB pages waste memory bandwidth and disk I/O.

### H. Scalability Characteristics
Vertically, PostgreSQL scales cleanly to dozens of CPU cores and hundreds of gigabytes of RAM via partitioned buffer/lock tables and `io_uring` Asynchronous/Direct I/O (`src/backend/storage/aio/`). Horizontally, native scaling is limited to read replicas (physical streaming replication) and single-node declarative partitioning; native shared-nothing distributed writes and distributed consensus do not exist in core PostgreSQL and remain the domain of external tooling (Patroni, Citus, Postgres-based distributed forks).

### I. Hardware Implications
- **CPU & Cache:** Volcano tuple-at-a-time execution causes instruction-cache misses and branch mispredictions; flat `ExprEvalStep[]` bytecode and LLVM JIT (`src/backend/jit/llvm/`) directly target this bottleneck.
- **RAM:** Double buffering between `shared_buffers` and the OS page cache wastes memory on large-RAM hosts, which the new Direct I/O (`io_method`) subsystem aims to eliminate.
- **NVMe/SSD:** Synchronous `pread()`/`fdatasync()` left NVMe queues underutilized; `read_stream.c` + `method_io_uring.c` unlock deep I/O queue depths.

### J. Engineering Lessons
- Never separate durability from page layout: 8 KiB pages on 4 KiB sectors require Full-Page Writes or double-write buffers.
- Every MVCC design trades read cost, write amplification, and garbage collection against each other; there is no free lunch.
- Clean internal abstractions (`MemoryContext`, `TableAmRoutine`, `IndexAmRoutine`) are the highest-leverage investment for long-term database longevity.

### K. Final Mental Model
Think of PostgreSQL as a **fleet of isolated OS worker processes (`postgres`) sharing a single 8 KiB-paged memory city (`shared_buffers`) and a single append-only journal (`pg_wal`)**. Every query is compiled from SQL text into a read-only `PlannedStmt` blueprint, executed top-down by pulling 8 KiB-resident row tuples through a `PlanState` pipeline, where every row carries its own birth (`xmin`) and death (`xmax`) timestamps so readers never block writers—and `VACUUM` sweeps the city afterward to reclaim space left behind.

---

## Source-Code Reference Table

| Subsystem | File | Key Symbols | Link |
|---|---|---|---|
| Entry Point | `src/backend/main/main.c` | `main`, `parse_dispatch_option` | [`main.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/main/main.c) |
| Postmaster | `src/backend/postmaster/postmaster.c` | `PostmasterMain`, `ServerLoop`, `BackendStartup` | [`postmaster.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/postmaster/postmaster.c) |
| Shared Memory | `src/backend/storage/ipc/ipci.c` | `CreateSharedMemoryAndSemaphores`, `RegisterBuiltinShmemCallbacks` | [`ipci.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/storage/ipc/ipci.c) |
| Traffic Cop | `src/backend/tcop/postgres.c` | `PostgresMain`, `exec_simple_query`, `exec_parse_message` | [`postgres.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/tcop/postgres.c) |
| Auth | `src/backend/libpq/auth.c` | `ClientAuthentication` | [`auth.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/libpq/auth.c) |
| Optimizer | `src/backend/optimizer/plan/planner.c` | `standard_planner`, `subquery_planner` | [`planner.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/optimizer/plan/planner.c) |
| Executor | `src/backend/executor/execMain.c` | `ExecutePlan`, `ExecProcNode` | [`execMain.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/executor/execMain.c) |
| Parallelism | `src/backend/executor/execParallel.c` | `ExecInitParallelPlan`, `ExecParallelSetupTupleQueues` | [`execParallel.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/executor/execParallel.c) |
| Heap & MVCC | `src/backend/access/heap/heapam_visibility.c` | `HeapTupleSatisfiesMVCC`, `HeapTupleSatisfiesMVCCBatch` | [`heapam_visibility.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/access/heap/heapam_visibility.c) |
| WAL & Recovery | `src/backend/access/transam/xlog.c` | `XLogFlush`, `CreateCheckPoint`, `StartupXLOG` | [`xlog.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/access/transam/xlog.c) |
| Buffer Mgr | `src/backend/storage/buffer/bufmgr.c` | `ReadBufferExtended` | [`bufmgr.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/storage/buffer/bufmgr.c) |
| AIO | `src/backend/storage/aio/README.md` | `pgaio_io_acquire`, `method_io_uring.c` | [`aio/README.md`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/storage/aio/README.md) |
| Lock Mgr | `src/backend/storage/lmgr/deadlock.c` | `DeadLockCheck`, `DeadLockCheckRecurse` | [`deadlock.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/storage/lmgr/deadlock.c) |
| B-tree | `src/backend/access/nbtree/nbtsearch.c` | `_bt_search` | [`nbtsearch.c`](https://github.com/postgres/postgres/blob/1b7e95c5d76d4945cb60d1697a3a0846e52e35ce/src/backend/access/nbtree/nbtsearch.c) |
