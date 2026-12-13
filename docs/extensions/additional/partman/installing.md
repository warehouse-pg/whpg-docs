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

Download the source from the [whpg-partman repository](https://github.com/warehouse-pg/whpg-partman) and build it on each host, with the WarehousePG `pg_config` on your `PATH`:

```bash
make install
```

To skip the background worker, run `make NO_BGW=1 install` instead.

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

Install the new whpg-partman package on every host in your cluster, then update the extension in each database where you registered it:

```sql
ALTER EXTENSION pg_partman UPDATE;
```

If you load the `pg_partman_bgw` background worker in `shared_preload_libraries` and the [release notes](release_notes.md) indicate changes to it, also restart WarehousePG with `gpstop -ar`.

After the update, `\dx pg_partman` shows the extension version, which matches the version in the [release notes](release_notes.md). For example, 4.7.4-WHPG.1 registers as extension version `4.7.4-WHPG.1`, and the first release, 4.7.4-WHPG, registers as extension version `4.7.4`.

::: warning
Don't drop and re-create the extension to upgrade it. `DROP EXTENSION` removes the `part_config`, `part_config_sub`, and `custom_time_partitions` tables, and the privileges granted on the extension's objects.
:::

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
