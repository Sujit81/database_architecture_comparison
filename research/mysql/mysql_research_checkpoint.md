# MySQL Research Checkpoint

**Date:** 2026-12-14  
**Inspected Commit:** `4573da3722ad8cb3395b032b06f990226dd2db4d` (`trunk`, `26.10.0.1` Innovation)

## 1. What Was Investigated
- Server Layer entry, thread-per-connection (`THD`), and command dispatch (`sql/mysqld.cc`, `sql/sql_parse.cc`).
- Pluggable storage engine boundary (`sql/handler.h`: `handlerton`, `handler`).
- Dual optimizers: traditional left-deep planner (`sql/sql_optimizer.cc`) and `DPHyp`-based Hypergraph Optimizer (`sql/join_optimizer/`), plus the `RowIterator` execution engine (`sql/sql_union.cc`: `CreateIteratorFromAccessPath`, `ExecuteIteratorQuery`).
- InnoDB internals (`storage/innobase/`): 16 KiB clustered B+Trees (`btr0cur.cc`), midpoint-insertion LRU Buffer Pool (`buf0buf.cc`), Doublewrite Buffer (`buf0dblwr.cc`), Undo-log MVCC (`read0types.h`: `ReadView`), Next-Key/Gap locking (`lock0lock.cc`), and dynamic 32-file Redo Log (`log0write.cc`).
- Binary Log & internal 2PC Group Commit (`sql/binlog.cc`: `MYSQL_BIN_LOG::ordered_commit`) and Group Replication (`plugin/group_replication/`).

## 2. Key Architectural Insights
- Separating `sql/` from `storage/innobase/` enabled pluggable engines but necessitated internal XA/2PC (`ordered_commit`) between the Server Binary Log and InnoDB Redo Log.
- InnoDB's clustered B+Tree + Undo-Log MVCC avoids PostgreSQL-style heap bloat and `VACUUM`, trading them for secondary index double-lookups and `ReadView` undo-chain traversal.
- MySQL 8.0–9.7/26.10 modernized the Server Layer (`RowIterator`, `AccessPath`, Transactional Data Dictionary, Hypergraph Optimizer) and tuned InnoDB defaults for NVMe (`O_DIRECT`, `innodb_io_capacity=10000`, Change Buffer & AHI off by default).

## 3. Remaining Gaps & Next Steps
- All 40 required sections and 20 Mermaid diagrams in `mysql_architecture_deep_dive.md` are complete and validated.
- Next: Synthesize all three validated investigations into `research/comparative/database_architecture_comparative_analysis.md`.
