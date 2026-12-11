---
title: Installing and upgrading whpg-partman
navTitle: Installing and upgrading
description: Install, upgrade, and uninstall the whpg-partman extension for WarehousePG.
---

Install whpg-partman on each host in your WarehousePG cluster, as it doesn't ship as part of the WarehousePG server package.

::: info Version availability

whpg-partman is available starting with WarehousePG 7.3.0.
:::

## Installing the extension

Download and install whpg-partman from the [whpg-partman repository](https://github.com/warehouse-pg/whpg-partman).

<!-- TODO: add build and installation steps from the repository, and how to distribute to all hosts. -->

## Registering whpg-partman

After you install whpg-partman on every host, create the extension in a dedicated schema in each database where you want to use it:

```sql
CREATE SCHEMA partman;
CREATE EXTENSION pg_partman SCHEMA partman;
```

## Verifying the installation

Confirm that `pg_partman` is registered in the database, and check the installed version:

```sql
\dx pg_partman
```

## Upgrading whpg-partman

Install the new whpg-partman package on every host in your cluster, then restart WarehousePG with `gpstop -ar`, or reconnect every session. Then update the extension in each database where you registered it:

```sql
ALTER EXTENSION pg_partman UPDATE;
```

After the update, the installed version is the version of the package you installed.

::: warning
Don't drop and re-create the extension to upgrade it. `DROP EXTENSION` removes the `part_config`, `part_config_sub`, and `custom_time_partitions` tables, and the privileges granted on the extension's objects.
:::

### Cleaning up leftover configuration

After you upgrade, remove the configuration of partition sets whose parent table no longer exists, using [`config_cleanup()`](using.md#cleaning-up-the-configuration-of-a-dropped-partition-set). Such partition sets include parent tables that were dropped with a plain `DROP TABLE`, and sub-partition parents that earlier retention runs dropped.

To list `part_config_sub` rows that earlier `undo_partition()` or retention runs left behind, run:

```sql
SELECT sub_parent
FROM partman.part_config_sub s
WHERE NOT EXISTS (
    SELECT 1 FROM partman.part_config c WHERE c.parent_table = s.sub_parent
);
```

`config_cleanup()` removes these rows as well.

<!-- TODO: add a query or loop that finds partition sets in part_config whose parent table no longer exists. -->

### Existing tables

Upgrading doesn't change existing tables:

-   Child tables created before the upgrade keep their storage. For example, they stay heap tables under an append-optimized parent table. If the storage must be uniform, re-create the child tables or convert them with `ALTER TABLE ... SET ACCESS METHOD ... WITH (...)`.
-   Template tables created before the upgrade keep their storage. A template table created while `default_table_access_method` was append-optimized carries the reloptions of that default, such as `compresstype=none`. Set the options you want with `ALTER TABLE ... SET (...)`.

## Uninstalling whpg-partman

```sql
DROP EXTENSION pg_partman;
```

::: warning
`DROP EXTENSION` removes the `part_config`, `part_config_sub`, and `custom_time_partitions` tables, so whpg-partman no longer manages your partition sets. Back up the configuration first if you plan to re-register the extension.
:::
