# MySQL Source-Code Investigation Notes
Commit: `4573da3722ad8cb3395b032b06f990226dd2db4d` (`trunk`, `26.10.0.1` Innovation)
Repo: `https://github.com/mysql/mysql-server`

## 1. Entry Points, Process/Thread Model & Server Layer
- `sql/mysqld.cc`: `mysqld_main(int argc, char **argv)` (`mysqld.cc:9206` / `10447`). Single OS process (`mysqld`), **thread-per-connection** model (`THD` class represents a client session/thread; optional Thread Pool plugin in Enterprise).
- `sql/sql_parse.cc`: `do_command(THD *thd)` (`line 1347`) -> `dispatch_command(thd, &com_data, command)` (`line 1748`) -> `mysql_parse()` -> `thd->sql_parser()` (Bison `sql_yacc.yy` + custom lexer `sql_lex.cc`) -> `mysql_execute_command()` (`line 3031`).
- **Pluggable Storage Engine Boundary (`sql/handler.h`)**:
  - `struct handlerton` (`handler.h:2852`): Engine-level metadata, transaction hooks (`prepare`, `commit`, `rollback`, `savepoint`), tablespace/DDL hooks.
  - `class handler` (`handler.h:4753`): Table-level cursor interface (`ha_rnd_init`, `ha_rnd_next`, `ha_index_read_map`, `ha_write_row`, `ha_update_row`, `ha_delete_row`). Implemented by InnoDB (`ha_innobase` in `storage/innobase/handler/ha_innodb.cc`), MyISAM, TempTable, etc.

## 2. Query Optimizer & Iterator Execution Engine
- **Two Optimizers**:
  1. **Traditional Cost-Based Optimizer (`sql/sql_optimizer.cc`, `sql/sql_planner.cc`)**: Left-deep join tree enumeration (`JOIN`, `QEP_TAB`), converted to `AccessPath` tree.
  2. **Hypergraph Join Optimizer (`sql/join_optimizer/`)**: `hypergraph.cc`, `make_join_hypergraph.cc`, `join_optimizer.cc`, `subgraph_enumeration.h` (DPhyp algorithm, bushy trees, Hash Join by default; enabled via `optimizer_switch="hypergraph_optimizer=on"`).
- **Iterator Executor (`sql/sql_union.cc`, `sql/iterators/`)**:
  - `CreateIteratorFromAccessPath()` (`sql_union.cc:669`) converts `AccessPath` into a `RowIterator` tree (`TableScanIterator`, `IndexRangeScanIterator`, `HashJoinIterator`, `AggregateIterator`).
  - `Query_expression::ExecuteIteratorQuery(THD *thd)` (`sql_union.cc:1068`) pulls rows via `RowIterator::Read()` (Volcano-style pull over `TABLE::record[0]` buffers).

## 3. InnoDB Storage Engine (`storage/innobase/`)
- **Clustered Index & 16 KiB Pages (`include/univ.i`, `btr/btr0cur.cc`)**:
  - Every InnoDB table is a **Clustered B+Tree** ordered by Primary Key (`btr_cur_search_to_nth_level` at `btr0cur.cc:618`). Secondary indexes store `(sec_key, primary_key)` — requiring a secondary-to-primary B+Tree lookup unless covering.
  - Default page size: 16 KiB (`UNIV_PAGE_SIZE_DEF`). Each row carries hidden `DB_TRX_ID` (6B) and `DB_ROLL_PTR` (7B) pointing into the Undo Log!
- **Buffer Pool (`buf/buf0buf.cc`)**:
  - `buf_page_get_gen()` (`buf0buf.cc:4473`). Divided into buffer pool instances (`innodb_buffer_pool_instances`). Uses a **midpoint-insertion LRU** (5/8 new sublist, 3/8 old sublist) to prevent full-table scans from thrashing hot OLTP pages.
  - **Doublewrite Buffer** (`buf0dblwr.cc`): Flushes 16 KiB pages sequentially to doublewrite area before writing to `.ibd` tablespaces to protect against 4 KiB torn pages.
  - **Change Buffer (`ibuf/`)**: Buffers non-unique secondary index page modifications when pages are not in the Buffer Pool (deprecated/default `none` in 8.4+ on fast NVMe).
  - **Adaptive Hash Index (AHI)**: Optional in-memory hash index over hot B+Tree leaf pages (default `OFF` in 8.4+ due to latch contention).

## 4. MVCC, Locking, Redo/Undo & Binlog 2PC
- **Undo-Based MVCC (`read/read0read.cc`, `include/read0types.h:49`)**:
  - Updates modify the clustered index record **in place** and write the before-image to the **Undo Log** (`trx/trx0undo.cc`).
  - `ReadView` (`m_low_limit_id`, `m_up_limit_id`, `m_ids`) checks `DB_TRX_ID` on a record; if invisible, InnoDB follows `DB_ROLL_PTR` down the undo chain to reconstruct the historical version!
  - Purge threads (`trx/trx0purge.cc`) asynchronously reclaim old undo logs once no `ReadView` needs them.
- **Locking (`lock/lock0lock.cc`)**:
  - `lock_rec_lock()` (`line 1849`) manages Record Locks (`LOCK_REC_NOT_GAP`), **Gap Locks** (`LOCK_GAP`), and **Next-Key Locks** (`LOCK_ORDINARY` = record + gap) to prevent phantom reads in `REPEATABLE READ` (default isolation level).
- **Redo Log (`log/log0write.cc`) & Binlog 2PC (`sql/binlog.cc`)**:
  - `log_write_up_to()` (`log0write.cc:1058`): Lock-free/sharded log buffer (`innodb_redo_log_capacity` dynamic ring of 32 files since 8.0.30).
  - `trx_commit_low()` (`trx0trx.cc:2191`).
  - **Internal XA / Two-Phase Commit (`MYSQL_BIN_LOG::ordered_commit` at `sql/binlog.cc:7530`)**: Coordinates InnoDB Redo Log (`Prepare` -> `fsync`) -> Server Binary Log (`Write` + `fsync` with Group Commit: Flush, Sync, Commit stages) -> InnoDB Redo Log (`Commit`). Ensures replication binlog and InnoDB storage never diverge on crash!
