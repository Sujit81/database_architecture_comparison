# PostgreSQL Research Checkpoint

**Date:** 2026-12-14  
**Inspected Commit:** `1b7e95c5d76d4945cb60d1697a3a0846e52e35ce` (`20devel`)

## 1. What Was Investigated
- Process & entry-point dispatch (`src/backend/main/main.c`, `src/backend/postmaster/postmaster.c`).
- Shared memory registration & IPC (`src/backend/storage/ipc/ipci.c`, `src/include/storage/subsystemlist.h`).
- Frontend/Backend protocol v3 & HBA authentication (`src/backend/tcop/postgres.c`, `src/backend/libpq/auth.c`).
- Query pipeline: Flex/Bison parser, parse analysis, rewrite, System R dynamic programming + GEQO optimizer (`src/backend/optimizer/plan/planner.c`, `README`), Volcano executor with flat `ExprEvalStep[]` and LLVM JIT (`src/backend/executor/`, `src/backend/jit/llvm/`).
- Storage & I/O: 8 KiB slotted pages, 23-byte `HeapTupleHeaderData`, Buffer Manager clock-sweep (`bufmgr.c`, `freelist.c`), and the new Asynchronous & Direct I/O subsystem (`src/backend/storage/aio/`).
- Concurrency & Durability: In-heap MVCC (`heapam_visibility.c`), HOT updates, `VACUUM` (`vacuumlazy.c`), 3-tier locking & wait-for deadlock detection (`lock.c`, `deadlock.c`), WAL (`xloginsert.c`, `xlog.c`) with Full-Page Writes, and physical/logical replication (`src/backend/replication/`).

## 2. Key Architectural Insights
- PostgreSQL's `RegisterBuiltinShmemCallbacks()` (`ipci.c` + `subsystemlist.h`) centralizes shared-memory sizing and initialization across ~40 subsystems, including the newer `AioShmemCallbacks`.
- In-heap MVCC (`t_xmin`/`t_xmax` in `HeapTupleHeaderData`) gives `O(1)` rollback and zero undo reconstruction on reads, but permanently shifts complexity onto `VACUUM`, HOT pruning, and XID freeze management.
- `ExprState->steps[]` flat bytecode + `ExecInterpExpr()` (and optional LLVM JIT) mitigates Volcano tuple-at-a-time interpretation overhead without changing the pull-based operator tree.

## 3. Remaining Gaps & Next Steps
- All 40 required sections and 21 Mermaid diagrams in `postgresql_architecture_deep_dive.md` are complete and validated.
- Next: Proceed to **DuckDB** (`duckdb/duckdb`, commit `d9a13d1b8b40f342a6661eded0831c4f7b24d62a`) investigation.
