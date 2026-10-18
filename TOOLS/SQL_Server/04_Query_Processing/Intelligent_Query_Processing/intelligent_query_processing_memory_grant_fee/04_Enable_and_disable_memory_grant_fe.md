---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_memory_grant_fee/04_Enable_and_disable_memory_grant_fe"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory grant feedback - Enable and disable memory grant feedback features

[← Percentile and persistence mode memory grant feedback](<03_Percentile_and_persistence_mode_me.md>) · [Considerations for memory grant feedback →](<05_Considerations_for_memory_grant_fe.md>) · section 4/5 of [Memory grant feedback](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about Memory grant feedback, part of the Intelligent Query Processing (IQP) feature set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Disable row mode memory grant feedback without changing the compatibility level

Row mode memory grant feedback can be disabled at the database or statement scope while still maintaining database compatibility level 150 and higher. To disable row mode memory grant feedback for all query executions originating from the database, execute the Transact-SQL statements within the context of the applicable database:

```sql
ALTER DATABASE SCOPED CONFIGURATION
SET ROW_MODE_MEMORY_GRANT_FEEDBACK = OFF;
```

To re-enable row mode memory grant feedback for all query executions originating from the database, execute the following within the context of the applicable database:

```sql
ALTER DATABASE SCOPED CONFIGURATION
SET ROW_MODE_MEMORY_GRANT_FEEDBACK = ON;
```

You can also disable row mode memory grant feedback for a specific query by designating `DISABLE_ROW_MODE_MEMORY_GRANT_FEEDBACK` as a [USE HINT query hint](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query#use_hint). For example:

```sql
SELECT *
FROM Person.Address
WHERE City = 'SEATTLE'
      AND PostalCode = 98104
OPTION (USE HINT('DISABLE_ROW_MODE_MEMORY_GRANT_FEEDBACK'));
```

A `USE HINT` query hint takes precedence over a [database scoped configuration](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql) or trace flag setting.

### Enable memory grant feedback persistence and percentile

Persistence and percentile feedback are [enabled by default](#percentile-and-persistence-mode-memory-grant-feedback) in Azure SQL Database and SQL Server 2022 (16.x).

Use database compatibility level 140 or higher for the database you're connected to when executing the query. You can change this via [ALTER DATABASE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level):

```sql
ALTER DATABASE <database_name>
SET COMPATIBILITY LEVEL = 140; -- or a higher value
```

The Query Store must be enabled for every database where the persistence portion of this feature is used.

### Disable percentile

To disable memory grant feedback percentile for all query executions originating from the database, execute the following within the context of the applicable database:

```sql
ALTER DATABASE SCOPED CONFIGURATION
SET MEMORY_GRANT_FEEDBACK_PERCENTILE_GRANT = OFF;
```

The default setting for `MEMORY_GRANT_FEEDBACK_PERCENTILE_GRANT` is `ON`.

### Disable persistence

To disable memory grant feedback persistence for all query executions originating from the database.

Execute the following within the context of the applicable database:

```sql
ALTER DATABASE SCOPED CONFIGURATION
SET MEMORY_GRANT_FEEDBACK_PERSISTENCE = OFF;
```

Disabling memory grant feedback persistence will also remove existing collected feedback.

The default setting for `MEMORY_GRANT_FEEDBACK_PERSISTENCE` is `ON`.
