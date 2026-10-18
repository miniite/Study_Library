---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_for_secondary_replicas/03_Enable_Query_Store_for_readable_se"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store for readable secondary replicas (preview) - Enable Query Store for readable secondary replicas

[← Supported high availability scenarios](<02_Supported_high_availability_scenar.md>) · [Remarks →](<04_Remarks.md>) · section 3/7 of [Query Store for readable secondary replicas (preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Query Store can be configured to monitor and tuning workloads on secondary read-only replicas.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-for-secondary-replicas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If Query Store isn't already enabled and in `READ_WRITE` mode on the primary replica, you must enable it before proceeding. Execute the following script for each desired database on the primary replica:

```sql
ALTER DATABASE [Database_Name]
    SET QUERY_STORE = ON (OPERATION_MODE = READ_WRITE);
```

To enable the Query Store on all readable secondary replicas, connect to the primary replica and execute the following script for each database that is to be enlisted to use the feature.

```sql
ALTER DATABASE [Database_Name]
    FOR SECONDARY
    SET QUERY_STORE = ON
    (OPERATION_MODE = READ_WRITE);
```

> **Note**
> Before SQL Server Management Studio (SSMS) version 21, the `FOR SECONDARY` syntax is valid but not recognized by IntelliSense. For SQL Server 2022, SSMS IntelliSense does not recognize the `FOR SECONDARY` syntax as valid, but it is valid.

### Enable automatic plan correction for secondary replicas

**Applies to**: SQL Server 2022 (16.x) and later versions, Azure SQL Database.

After enabling Query Store for secondary replicas, you can optionally enable automatic tuning to allow the automatic plan correction feature to force plans on secondary replicas. This enables the query optimizer to automatically identify and fix query performance issues caused by execution plan regressions on secondary replicas.

To enable automatic plan correction for secondary replicas, connect to the primary replica and execute the following script for each desired database:

```sql
ALTER DATABASE [Database_Name]
FOR SECONDARY
SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON);
```

#### Disable Query Store for secondary replicas

To disable the Query Store for secondary replicas feature on all secondary replicas, connect to the `master` database on the `primary` replica and execute the following script for each desired database:

```sql
ALTER DATABASE [Database_Name]
    FOR SECONDARY
    SET QUERY_STORE = ON
    (OPERATION_MODE = READ_ONLY);
```

### Validate Query Store is enabled on secondary replicas

You can validate that Query Store is enabled on a `secondary` replica by connecting to the database on the secondary replica and execute the following T-SQL statement:

```sql
SELECT desired_state_desc,
       actual_state_desc,
       readonly_reason
FROM sys.database_query_store_options;
```

The results from querying the [sys.database_query_store_options](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-query-store-options-transact-sql) catalog view should indicate that the Query Store's actual state is `READ_CAPTURE_SECONDARY` with a `readonly_reason` of `8`.

| `desired_state_desc` | `actual_state_desc` | `readonly_reason` |
| --- | --- | --- |
| `READ_CAPTURE_SECONDARY` | `READ_CAPTURE_SECONDARY` | `8` |
