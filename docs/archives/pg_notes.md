# PostgreSQL Source-Code Investigation Notes
Commit: `1b7e95c5d76d4945cb60d1697a3a0846e52e35ce` (`20devel`, post-PG 19)
Repo: `https://github.com/postgres/postgres`

## 1. Entry Points & Process Architecture
- `src/backend/main/main.c`: `main(int argc, char *argv[])` -> `MemoryContextInit()`, `MyProcPid = getpid()`, `set_stack_base()`, `check_root()`, dispatches via `DispatchOption` to:
  - `PostmasterMain` (`src/backend/postmaster/postmaster.c:496`)
  - `BootstrapModeMain` (`DISPATCH_CHECK` / `DISPATCH_BOOT`)
  - `SubPostmasterMain` (`DISPATCH_FORKCHILD` under `EXEC_BACKEND`, e.g. Windows)
  - `PostgresSingleUserMain` (`DISPATCH_SINGLE`)
  - `GucInfoMain` (`DISPATCH_DESCRIBE_CONFIG`)
- `src/backend/postmaster/postmaster.c`:
  - `PostmasterMain` -> `CreateSharedMemoryAndSemaphores()` (`src/backend/storage/ipc/ipci.c:120`) -> `ServerLoop()` (`postmaster.c:1677`) -> `BackendStartup(&s)` (`postmaster.c:3600`) forks a dedicated OS process per client connection (`fork()`, or `CreateProcess` under `EXEC_BACKEND`).
  - Auxiliary processes: Checkpointer, BgWriter, WalWriter, WalReceiver, AutoVacuumLauncher, SysLogger, Archiver, SlotSync, WalSummarizer, BackgroundWorkers.
- `src/backend/storage/ipc/ipci.c` & `src/include/storage/subsystemlist.h`:
  - `RegisterBuiltinShmemCallbacks()` registers `ShmemCallbacks` for all shared memory subsystems (`LWLockCallbacks`, `dsm_shmem_callbacks`, `XLOGShmemCallbacks`, `CLOGShmemCallbacks`, `BufferManagerShmemCallbacks`, `LockManagerShmemCallbacks`, `PredicateLockShmemCallbacks`, `ProcGlobalShmemCallbacks`, `ProcArrayShmemCallbacks`, `AioShmemCallbacks`, etc.).

## 2. Client-Server Protocol & Authentication
- `src/backend/libpq/auth.c`: `ClientAuthentication(Port *port)` (`auth.c:376`) reads `pg_hba.conf`, supports trust, reject, md5, scram-sha-256, cert, gss, sspi, ldap, radius, pam, bsd, peer, ident; invokes `ClientAuthentication_hook`.
- Wire protocol v3 (Frontend/Backend protocol): Simple Query (`Q` -> `exec_simple_query`) and Extended Query (`P` Parse -> `exec_parse_message`, `B` Bind -> `exec_bind_message`, `E` Execute -> `exec_execute_message`, `S` Sync).
- `src/backend/tcop/postgres.c`: `PostgresMain(const char *dbname, const char *username)` (`postgres.c:4386`) runs the main command loop reading messages from `libpq` (`pqcomm.c`).

## 3. Query Processing Pipeline
- `exec_simple_query(const char *query_string)` (`src/backend/tcop/postgres.c:1043`):
  1. `pg_parse_query(query_string)` (`postgres.c:630`) -> Bison/Flex (`src/backend/parser/gram.y`, `scan.l`) -> `List` of `RawStmt` parse trees.
  2. `pg_analyze_and_rewrite_fixedparams()` (`postgres.c:696`) -> Parse analysis (`src/backend/parser/analyze.c`, name/type resolution, `Query` tree) -> Rewrite (`src/backend/rewrite/rewriteHandler.c`, views/rules).
  3. `pg_plan_queries()` (`postgres.c:1001`) -> `pg_plan_query()` -> `planner()` -> `standard_planner()` (`src/backend/optimizer/plan/planner.c:357`) -> `subquery_planner()` (`planner.c:781`) -> `query_planner()` -> `make_one_rel()` -> `create_plan()` -> `PlannedStmt`.
  4. `CreatePortal()` / `PortalStart()` / `PortalRun()` (`src/backend/tcop/pquery.c:788`) -> `PortalRunSelect()` / `PortalRunUtility()` / `PortalRunMulti()` -> `ExecutorStart()` / `ExecutorRun()` / `ExecutePlan()` (`src/backend/executor/execMain.c:1715`) -> `ExecProcNode()` (`src/backend/executor/execProcnode.c`).

## 4. Query Optimizer & Execution Engine
- `src/backend/optimizer/README` & `planner.c`:
  - `RelOptInfo` represents base relations and join relations; `Path` nodes represent access/join methods; `add_path()` prunes dominated paths.
  - Dynamic programming join search (`join_search_one_level` in `src/backend/optimizer/path/allpaths.c`) + GEQO (`src/backend/optimizer/geqo/`) when `geqo_threshold` (default 12) is exceeded.
  - `EquivalenceClass` for transitive equality deduction; `SpecialJoinInfo` for outer/semi/anti join legality (`join_is_legal`).
- `src/backend/executor/README`, `execMain.c`, `execProcnode.c`:
  - Volcano-style demand-pull iterator model (`ExecInitNode` -> `ExecProcNode` -> `ExecEndNode`).
  - Flat expression evaluation (`ExprState->steps[]` of `ExprEvalStep`, interpreted by `ExecInterpExpr` in `execExprInterp.c`, or compiled to native machine code via LLVM JIT in `src/backend/jit/llvm/llvmjit_expr.c` + `llvmjit_deform.c`).
  - Parallel query (`src/backend/executor/execParallel.c`): `ExecInitParallelPlan`, `shm_mq_handle` tuple queues over dynamic shared memory (`dsm`), `Gather` / `Gather Merge` nodes.

## 5. Storage, Buffer Manager, AIO, MVCC, WAL, Locking, Indexes
- Storage: 8 KiB pages (`BLCKSZ = 8192`), slotted page layout (`PageHeaderData` in `src/include/storage/bufpage.h`), Heap Tuple (`HeapTupleHeaderData`, 23 bytes + `t_bits` in `src/include/access/htup_details.h`), TOAST (`tuptoaster.c`) for oversized attributes (> ~2 KiB), Free Space Map (`fsm`), Visibility Map (`vm` for index-only scans & vacuum skipping), Table Access Method (`tableam.h`).
- Buffer Manager: `src/backend/storage/buffer/bufmgr.c` (`ReadBufferExtended`), `freelist.c` (`StrategyGetBuffer`, clock-sweep eviction + ring buffers `BufferAccessStrategy` for bulk ops).
- Asynchronous & Direct I/O (`src/backend/storage/aio/`): `PgAioHandle`, `pgaio_io_acquire`, `method_io_uring.c`, `method_worker.c`, `method_sync.c`, `read_stream.c`.
- MVCC & Vacuum: `src/backend/access/heap/heapam.c` (`heap_insert`, `heap_update`, `heap_delete`), `heapam_visibility.c` (`HeapTupleSatisfiesMVCC`, `HeapTupleSatisfiesMVCCBatch`), hint bits (`HEAP_XMIN_COMMITTED`, `HEAP_XMAX_COMMITTED`), HOT (Heap-Only Tuples), `vacuumlazy.c` (`lazy_scan_heap`, `heap_page_prune`) + `autovacuum.c` + XID wraparound freezing.
- WAL & Recovery: `src/backend/access/transam/xloginsert.c` (`XLogInsert`, `XLogInsertRecord`), `xlog.c` (`XLogFlush`, `CreateCheckPoint`, `StartupXLOG`), Full-Page Writes (`full_page_writes`) to prevent torn pages, ARIES-style redo recovery.
- Locking: `src/backend/storage/lmgr/lock.c` (`LockAcquireExtended`, heavyweight relation/tuple/transaction locks), `lwlock.c` (lightweight locks), `deadlock.c` (`DeadLockCheck`, `DeadLockCheckRecurse` wait-for graph cycle detection), `predicate.c` (SSI `PredicateLockShmemCallbacks` for Serializable isolation).
- Indexes: B-tree (`src/backend/access/nbtree/nbtsearch.c`, `_bt_search`, Lehman-Yao concurrent B-link tree), Hash, GiST (`gist.c`), SP-GiST, GIN (`gininsert.c`), BRIN (Block Range Index).
- Memory Management: `src/backend/utils/mmgr/` (`mcxt.c`, `aset.c` AllocSet, `generation.c`, `slab.c`, `bump.c`, `dsa.c` Dynamic Shared Areas).
- Replication: Physical streaming (`walsender.c`, `walreceiver.c`) and Logical decoding/replication (`src/backend/replication/logical/decode.c`, `reorderbuffer.c`, `worker.c`, `sequencesync.c`).
