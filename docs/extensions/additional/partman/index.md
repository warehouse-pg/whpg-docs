---
title: whpg-partman
description: Automate time-based and serial ID partition management in WarehousePG with the whpg-partman extension.
navigation:
  - release_notes
  - installing
  - using
---

::: info Version availability

whpg-partman is available starting with WarehousePG 7.3.0.
:::

The whpg-partman extension automates the creation, maintenance, and retention of time-based and serial ID-based partition sets in WarehousePG (WHPG). Instead of manually creating new child partitions and dropping old ones, you configure a partition set once, and whpg-partman keeps it up to date.

The WarehousePG whpg-partman extension is based on the [pg_partman extension](https://github.com/pgpartman/pg_partman) for PostgreSQL. The [release notes](release_notes.md) list the pg_partman version each release is based on. The source is in the [whpg-partman repository](https://github.com/warehouse-pg/whpg-partman). See [Limitations](using.md#limitations) before you use whpg-partman on WarehousePG.

To get started with whpg-partman, see:

-   [Release notes](release_notes.md)
-   [Installing and upgrading whpg-partman](installing.md)
-   [Using whpg-partman](using.md)
