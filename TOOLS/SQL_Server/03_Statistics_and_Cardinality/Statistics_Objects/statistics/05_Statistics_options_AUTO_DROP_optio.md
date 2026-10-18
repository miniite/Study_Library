---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects/statistics/05_Statistics_options_AUTO_DROP_optio"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Statistics_Objects"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statistics - Statistics options - AUTO_DROP option

[← Statistics options - AUTO_UPDATE_STATISTICS_ASYNC](<04_Statistics_options_AUTO_UPDATE_STA.md>) · [Statistics options - INCREMENTAL →](<06_Statistics_options_INCREMENTAL.md>) · section 5/11 of [Statistics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - The Query Optimizer uses statistics to create query plans that improve query performance. Learn about concepts and guidelines for using query optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to**: Azure SQL Database, Azure SQL Managed Instance, and starting with SQL Server 2022 (16.x)

In SQL Server prior to SQL Server 2022 (16.x), if you manually create statistics or use a third-party tool on a user database, those statistics objects can block or interfere with schema changes.

Starting with SQL Server 2022 (16.x), the auto drop option is enabled by default on all new and migrated databases. If you enable the `AUTO_DROP` property, the database creates statistics objects in a mode such that a subsequent schema change *isn't* blocked by the statistic object, but instead the statistics are dropped as necessary. In this way, manually created statistics with auto drop enabled behave like auto-created statistics.

In Azure SQL Database, Azure SQL Managed Instance, and SQL Server 2022 (16.x) and later versions, automatically created statistics always behave as though the [AUTO_DROP](<_index.md>) is enabled.

> **Note**
> Trying to set or unset the auto drop property on auto-created statistics can raise errors. Auto-created statistics always uses auto drop. Some backups, when restored, can have this property set incorrectly until the next time the statistics object is updated (manually or automatically). However, auto-created statistics always behave like auto drop statistics. When restoring a database to SQL Server 2022 (16.x) from a previous version, it's recommended to execute `sp_updatestats` on the database, setting the proper metadata for the statistics auto drop feature.

For example, to manually create a statistics object on the `dbo.DatabaseLog` table:

```sql
CREATE STATISTICS [mystats]
    ON [dbo].[DatabaseLog]([DatabaseLogID], [PostTime], [DatabaseUser])
    WITH AUTO_DROP = ON;
```

For example, to update a statistics object auto drop setting on the `dbo.DatabaseLog` table:

```sql
UPDATE STATISTICS [dbo].[DatabaseLog] ([mystats])
    WITH AUTO_DROP = ON;
```

To evaluate the auto drop setting on existing statistics, use the `auto_drop` column in `sys.stats`:

```sql
SELECT object_id,
       [name],
       auto_drop
FROM sys.stats;
```

For more information, see [AUTO_DROP](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-statistics-transact-sql#auto_drop---on--off-).
