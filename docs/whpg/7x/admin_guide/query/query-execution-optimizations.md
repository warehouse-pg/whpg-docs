---
title: Query Execution Optimizations
description: How Staged Scan, runtime filters, and the window top-N optimization speed up analytic queries in WarehousePG 7.7 and later, and how to recognize and control them.

---

Starting with WarehousePG 7.7.0, the query planner and executor include three optimizations that reduce the amount of data a query reads, moves, and sorts. All three are on by default, both the Postgres-based planner and GPORCA choose them by cost, and none of them changes query results.

| Optimization | What it saves | Configuration parameter |
| ------------ | ------------- | ----------------------- |
| [Staged Scan](#staged-scan) | Decompressing columns of append-optimized column-oriented (AOCO) tables for rows that a filter rejects | [`whpg_enable_staged_scan`](../../ref_guide/config_params/guc-list.md#whpg_enable_staged_scan) |
| [Runtime filters](#runtime-filters) | Reading and processing probe-side rows of a hash join that have no match | [`whpg_enable_runtime_filter`](../../ref_guide/config_params/guc-list.md#whpg_enable_runtime_filter), [`whpg_runtime_filter_max_size`](../../ref_guide/config_params/guc-list.md#whpg_runtime_filter_max_size) |
| [Window top-N](#window-top-n) | Redistributing, sorting, and ranking rows that can't be in the top N of their group | [`whpg_enable_window_topn`](../../ref_guide/config_params/guc-list.md#whpg_enable_window_topn) |

Because these optimizations change query plans, `EXPLAIN` output for the same query differs from earlier releases. To compare performance or get the earlier plans back, set the parameter for the optimization to `off`. You can set each parameter for a session, a role, a database, or the whole cluster:

```sql
SET whpg_enable_staged_scan = off;
SET whpg_enable_runtime_filter = off;
SET whpg_enable_window_topn = off;
```

## Staged Scan

A regular scan of an AOCO table reads and decompresses every column that the query needs for every row in a block. When a predicate is selective, most of that work is wasted on rows that the predicate then rejects.

A Staged Scan splits the work into two phases:

1.  The scan reads only the columns that the filter uses, and records the rows that pass.
2.  The scan decompresses the remaining columns only in the blocks that hold those rows.

The benefit grows with the number of columns that the query returns, the cost of decompressing them, and the selectivity of the filter. The optimizer decides by cost whether to use a Staged Scan, so a query whose filter keeps most of its rows is planned and run as before.

In a test, a query of the form `SELECT count(*), sum(amount), max(note) FROM t WHERE customer = 4242` on a 30-million-row AOCO table with zstd compression, run on a cluster with three primary segments from a warm cache, went from 598 ms to 100 ms.

### Recognizing a Staged Scan in EXPLAIN

`EXPLAIN` shows the scan as a `Staged Seq Scan` node, or a `Dynamic Staged Seq Scan` node for a partitioned table, with a `Stages:` line. `EXPLAIN ANALYZE` adds these counts:

-   `Stage Survivors` is the number of rows that passed the filter in the first phase.
-   `Stage Blocks` is the number of blocks for which the scan decompressed the remaining columns.
-   `Stage Fallback` appears when the scan read segment files in the ordinary way instead of in stages.

### Controlling Staged Scan

Set [`whpg_enable_staged_scan`](../../ref_guide/config_params/guc-list.md#whpg_enable_staged_scan) to `off` to prevent the optimizer from choosing a Staged Scan.

## Runtime filters

In a hash join, the executor reads one input, the *build side*, into a hash table, and then reads the other input, the *probe side*, and looks up each row in the hash table. Rows of the probe side that have no match in the hash table are read, and often decompressed and moved, only to be thrown away by the join.

A runtime filter avoids that work. After the hash join builds its hash table, it gives the probe-side scan a filter over the join keys. The scan then drops the rows that can't have a match as it reads them. On an AOCO table, the filter runs in the first phase of a [Staged Scan](#staged-scan), so the other columns of the dropped rows are never decompressed.

In a test on TPC-DS at scale factor 30, with GPORCA on a three-segment cluster from a warm cache, 62 of the 95 timed queries got a runtime filter. The time of those queries went from 97.0 s to 73.8 s (−23.9%), and the time of all 95 queries went from 313.2 s to 280.5 s (−10.4%). Every query returned the same rows with the optimization on and off.

### When a runtime filter applies

A runtime filter applies when:

-   The probe-side scan is a `Seq Scan` or a `Dynamic Seq Scan` that runs in the same slice as the join, with no Motion in between. This includes the partition scans under an `Append`.
-   The join key is a plain column. For a join on several columns, the filter covers one of them.
-   The join is not a left, anti, or full join. Those joins keep the probe rows that have no match, so there is nothing to filter.

### Recognizing a runtime filter in EXPLAIN

`EXPLAIN ANALYZE` reports the rows that a runtime filter removed under the scan, summed over all segments:

```text
Rows Removed by Runtime Filter: 5900000
```

The count is separate from `Rows Removed by Filter`, which counts the rows removed by the query's own predicates.

### Controlling runtime filters

-   Set [`whpg_enable_runtime_filter`](../../ref_guide/config_params/guc-list.md#whpg_enable_runtime_filter) to `off` to turn runtime filters off.
-   Use [`whpg_runtime_filter_max_size`](../../ref_guide/config_params/guc-list.md#whpg_runtime_filter_max_size) to set the maximum memory for one runtime filter. The default is `4MB`; the range is 64kB to 64MB.

## Window top-N

Many analytic queries ask for the top N rows of each group: the 3 best-selling products per region, the 100 largest accounts per country, the latest 10 events per device. In SQL this is a ranking window function in a subquery, with a filter on the rank in the outer query:

```sql
SELECT region, product_id, amount
FROM (SELECT region, product_id, amount,
             rank() OVER (PARTITION BY region ORDER BY amount DESC) AS rk
      FROM sales) ranked
WHERE rk <= 3;
```

Before WarehousePG 7.7.0, WarehousePG ran this query in the most expensive way. It sent every row of `sales` across the interconnect to the segment that owns its `region`, sorted all of them, and ranked all of them. Only then did the outer query throw away everything except 3 rows per region.

WarehousePG 7.7.0 applies the `rk <= 3` filter early. Each segment first keeps only the rows that can still be in the top 3 of their region, and only those rows are redistributed, sorted, and ranked. Both GPORCA and the Postgres-based planner use the optimization.

### Which queries benefit

The optimization applies when all of the following are true:

-   The window function is `row_number()`, `rank()`, or `dense_rank()`.
-   The outer query filters its result with `<`, `<=`, or `=` against a constant, for example `rk <= 10`, `rk < 10`, `10 >= rk`, or `rk = 1`. The constant can be any integer type. With the Postgres-based planner it can also be a parameter of a prepared statement.
-   The window function is computed in a subquery or a view, and the filter is in the query that reads it.
-   The subquery has no `LIMIT`, `OFFSET`, or `DISTINCT ON`.
-   If the query uses several windows with different `OVER` clauses, only the window that is evaluated last gets the early filter.
-   Other window functions of the same `OVER` clause do not look past the current row. Running totals such as `sum(amount) OVER (PARTITION BY ... ORDER BY ...)` are fine with `rank()` and `dense_rank()`. With `row_number()` they need a `ROWS` frame, for example `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, because `row_number()` can split a group of tied rows. Functions such as `lead()`, `ntile()`, `percent_rank()`, `cume_dist()`, and `last_value()` prevent the optimization, as does a frame that ends after the current row.

`PARTITION BY` is optional. Without it, each segment keeps its own top N rows before they are gathered.

The gain is largest when N is small compared with the number of rows per group, and when the window's input is large, for example the output of a join or an aggregation over a fact table.

These forms are not optimized, because a row can't be ruled out early: `rk > N`, `rk >= N`, and filters on other window functions such as `sum()` or `lag()`.

### Controlling window top-N

The optimization is on by default, and the optimizer decides by cost whether to use it, so a query whose filter keeps most of its rows gets the same plan as before. Set [`whpg_enable_window_topn`](../../ref_guide/config_params/guc-list.md#whpg_enable_window_topn) to `off` to get the earlier plans back, for example to compare performance:

```sql
SET whpg_enable_window_topn = off;
```

### Recognizing window top-N in EXPLAIN

The early filter appears in the plan as a `WindowTopN` node below the window's Redistribute Motion. The node shows the partitioning columns, the window order, and the filter it applies (`Top N`). The plans below come from a 3-segment test cluster, a 2-million-row table distributed by `product_id` with 20 regions, and the query above, using the Postgres-based planner.

With `whpg_enable_window_topn = off`, every row is redistributed and sorted. On the busiest segment the Sort receives 800,000 rows and spills 100 MB to disk, and the filter then removes all but 24 of them:

```text
 Gather Motion 3:1  (slice1; segments: 3) (actual rows=60 loops=1)
   ->  Subquery Scan on ranked (actual rows=24 loops=1)
         Filter: (ranked.rk <= 3)
         Rows Removed by Filter: 799976
         ->  WindowAgg (actual rows=800000 loops=1)
               Partition By: sales_doc.region
               Order By: sales_doc.amount
               ->  Sort (actual rows=800000 loops=1)
                     Sort Key: sales_doc.region, sales_doc.amount DESC
                     Sort Method:  external merge  Disk: 102777kB
                     ->  Redistribute Motion 3:3  (slice2; segments: 3) (actual rows=800000 loops=1)
                           Hash Key: sales_doc.region
                           ->  Seq Scan on sales_doc (actual rows=667670 loops=1)
 Optimizer: Postgres-based planner
```

With `whpg_enable_window_topn = on` (the default), `WindowTopN` keeps 60 of each segment's 667,670 rows, 3 per region. The Motion moves 72 rows instead of 800,000, and the Sort runs in 89 kB of memory:

```text
 Gather Motion 3:1  (slice1; segments: 3) (actual rows=60 loops=1)
   ->  Subquery Scan on ranked (actual rows=24 loops=1)
         Filter: (ranked.rk <= 3)
         Rows Removed by Filter: 48
         ->  WindowAgg (actual rows=72 loops=1)
               Partition By: sales_doc.region
               Order By: sales_doc.amount
               ->  Sort (actual rows=72 loops=1)
                     Sort Key: sales_doc.region, sales_doc.amount DESC
                     Sort Method:  quicksort  Memory: 89kB
                     ->  Redistribute Motion 3:3  (slice2; segments: 3) (actual rows=72 loops=1)
                           Hash Key: sales_doc.region
                           ->  WindowTopN (actual rows=60 loops=1)
                                 Partition By: sales_doc.region
                                 Order By: sales_doc.amount DESC
                                 Top N: rank() <= 3
                                 ->  Seq Scan on sales_doc (actual rows=667670 loops=1)
 Optimizer: Postgres-based planner
```

Both runs return the same 60 rows. GPORCA produces the same `WindowTopN` node, with a `Result` node in place of the `Subquery Scan`.

When the table is already distributed by the `PARTITION BY` columns, the plan has no Redistribute Motion. The optimizer can still place `WindowTopN` directly below the window's Sort, which then sorts only the kept rows.

In some cases the Postgres-based planner can't use the `WindowTopN` node. One example is a `rank()` or `dense_rank()` without `ORDER BY`. Another is a partitioning column whose data type has no hash support. A third is a filter that is expected to keep more rows than fit in memory. The planner then applies the early filter with existing nodes: a `Sort`, a `WindowAgg`, and a `Result` with a filter, below the Motion. This form saves less, because it still sorts each segment's rows.

### Performance

TPC-DS query 67 ranks products within each category and keeps the top 100 (`rk <= 100`). Its window input is the output of a `ROLLUP` over the `store_sales` fact table. The runs below used the same build, data, and settings for each pair, with only `whpg_enable_window_topn` changed. Each query ran from a cold cache, and the results were identical with the optimization on and off.

| Query 67                     | Off                  | On                | Change             |
| ---------------------------- | -------------------- | ----------------- | ------------------ |
| 1 TB, GPORCA                 | 836 s                | 222 s             | −73%, 3.8× faster  |
| 1 TB, Postgres-based planner | 786 s                | 275 s             | −65%, 2.9× faster  |
| 10 TB, GPORCA                | 2,456 s (41 min)     | 665 s (11 min)    | −73%, 3.7× faster  |

![Query 67 run time with window top-N off and on](../../images/window_topn_q67_time.png)

The 1 TB tests ran on an AWS m7i.24xlarge instance (96 vCPU) with 24 primary segments. The 10 TB tests ran on an AWS i7i.48xlarge instance (192 vCPU) with 48 primary segments. Both used append-optimized column-oriented tables with zstd compression, `statement_mem = 512MB`, and no mirrors.

#### The whole TPC-DS run

Without the optimization, query 67 is one of the slowest queries of TPC-DS. At 1 TB with GPORCA it is the slowest of the 99 queries and takes 21% of the run's total time. With the Postgres-based planner at 1 TB, and with GPORCA at 10 TB, it is the second slowest and takes 14% and 15%. With the optimization its share drops to 5% to 7%, and the whole run becomes noticeably shorter. The other 98 queries take the same time either way.

| All 99 TPC-DS queries        | Off                  | On                           | Change                  |
| ---------------------------- | -------------------- | ---------------------------- | ----------------------- |
| 1 TB, GPORCA                 | 3,917 s              | 3,296 s                      | −15.9%                  |
| 1 TB, Postgres-based planner | 5,733 s              | 5,239 s                      | −8.6%                   |
| 10 TB, GPORCA                | 16,133 s (4.5 h)     | 14,343 s (4.0 h), estimated  | −11.1%, 30 min shorter  |

![Total run time of all 99 TPC-DS queries with window top-N off and on](../../images/window_topn_tpcds_total.png)

At 1 TB, both totals were measured by running all 99 queries. The other 98 queries take the same time with the optimization on and off (−0.2% with GPORCA and +0.3% with the Postgres-based planner, within run-to-run variation), so the whole gain comes from query 67. At 10 TB, query 67 was measured by itself with the optimization on. `EXPLAIN` of all 99 queries shows that only query 67 and query 44 change plan, and query 44 takes the same time either way (99.3 s and 99.4 s). The 10 TB total with the optimization on is therefore the measured run with the optimization off, with those two queries replaced by their measured times.

#### Where the time goes

At 10 TB, the window's sort used to spill 372 GiB to disk. With the optimization the sort runs in memory, using about 16 MB across all segments. Most of the remaining time is spent in the `ROLLUP` below the window, which this optimization does not change.

![Query 67 resource use at 10 TB with window top-N off and on](../../images/window_topn_q67_resources.png)

### How window top-N works

`row_number()`, `rank()`, and `dense_rank()` count how many rows sort ahead of a row within its partition. A segment holds only part of each partition, so it sees only some of the rows ahead. A row's rank on its own segment can therefore never be higher than its final rank. If a row is already outside the top N on its own segment, it is outside the top N in the result as well, and it can be dropped before the data is redistributed.

`WindowTopN` applies this rule in a single pass over each segment's rows, without sorting them. It keeps a small heap of the best N rows for each partition value. The window function and the outer filter stay in the plan unchanged, so the final ranks are computed over the kept rows exactly as before. Ties are handled the same way as before: rows tied at the N-th place are kept for `rank()` and `dense_rank()`.

`WindowTopN` keeps the rows it holds in memory and never spills to disk. If the kept rows don't fit in the memory given to the operator, it stops filtering. It returns the rows it holds and passes the rest of its input through unchanged, so the query still returns the correct result, only with less savings. The optimizer avoids this case: when it estimates that the kept rows won't fit in memory, it doesn't choose `WindowTopN`.

**Parent topic:** [SQL: Querying Data](index.md)
