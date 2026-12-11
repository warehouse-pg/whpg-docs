---
title: whpg-partman release notes
navTitle: Release notes
description: Release notes for the whpg-partman extension for WarehousePG.
---

The whpg-partman documentation describes the latest version, including minor releases and patches. These release notes cover what's new in each release.

## 4.7.4-WHPG.2

Release date: December 1, 2026

Based on [pg_partman](https://github.com/pgpartman/pg_partman) 4.7.4.

### New features

-   Added the `config_cleanup()` function, which removes the configuration of a partition set after you drop its parent table. See [Cleaning up the configuration of a dropped partition set](using.md#cleaning-up-the-configuration-of-a-dropped-partition-set).

### Bug fixes

-   Fixed `run_maintenance()` stopping maintenance of every partition set when one partition set had an error. It now raises a warning and skips only that set.
-   Fixed `create_parent()` on a table that already has a configuration failing with a duplicate key error on `part_config`. The function now raises an error with a hint to use `config_cleanup()`.
-   Fixed `undo_partition()`, `drop_partition_id()`, and `drop_partition_time()` leaving a row behind in `part_config_sub`. WarehousePG doesn't enforce the `ON DELETE CASCADE` foreign key between `part_config` and `part_config_sub`, so child tables of a re-created table with the same name were sub-partitioned with the old settings. These functions now remove the `part_config_sub` row together with the `part_config` row.
-   Fixed `drop_partition_id()` and `drop_partition_time()` leaving behind the configuration of sub-partition parents that retention drops together with a child table. Every `run_maintenance()` run raised a warning for each of these rows.
-   Fixed `run_maintenance()` failing with the error `column "v_partition_time" does not exist` when you use pg_jobmon and the next partition time is outside the supported range. The failure stopped maintenance of every partition set.
-   Fixed `run_maintenance()` refreshing a subscription in `subscription_refresh` once for every partition set that uses it. It now refreshes each subscription once per run.

### Upgrade considerations

After you run `ALTER EXTENSION pg_partman UPDATE` in each database, use `config_cleanup()` to remove the configuration of partition sets whose parent table was dropped. See [Upgrading whpg-partman](installing.md#upgrading-whpg-partman).

## 4.7.4-WHPG.1

Release date: July 15, 2026

Based on [pg_partman](https://github.com/pgpartman/pg_partman) 4.7.4. For earlier upstream changes, see the [pg_partman changelog](https://github.com/pgpartman/pg_partman/blob/master/CHANGELOG.md).

### Bug fixes

-   Fixed child tables not inheriting the storage of their parent table. Previously, `create_parent()`, `create_partition_time()`, and `create_partition_id()` created child tables as standalone tables, so an append-optimized (row or column) parent table got heap child tables that lost its reloptions and column encodings. Child tables, the default partition, sub-parent tables, and partitions that `run_maintenance()` creates later now keep the access method, reloptions, and column encodings of the parent table. The same applies to the pg_partman template table. whpg-partman applies template reloptions to a child table only when the template and the child table have the same access method. Otherwise, it raises a notice that lists the skipped options. Heap parent tables are unaffected.
-   Fixed `partition_data_time()`, `partition_data_id()`, and `undo_partition()` failing with the error `writable CTE queries cannot be themselves writable`. WarehousePG doesn't support writable CTEs, so the functions no longer use them. `partition_data_time()` and `partition_data_id()` now move rows with `INSERT ... SELECT` followed by `DELETE`, and they still report the number of rows moved.

### Upgrade considerations

Run `ALTER EXTENSION pg_partman UPDATE` in each database where you registered the extension. Don't drop and re-create the extension to upgrade it. See [Upgrading whpg-partman](installing.md#upgrading-whpg-partman).

-   Existing child tables aren't changed. Child tables created before the upgrade keep their storage, such as heap storage under an append-optimized parent table. Only child tables created afterward inherit the storage of the parent table.
-   Existing template tables keep their storage.
