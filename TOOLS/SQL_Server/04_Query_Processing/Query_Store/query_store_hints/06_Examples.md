---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_hints/06_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store hints - Examples

[← Query Store hints and feature interoperability](<05_Query_Store_hints_and_feature_inte.md>) · [Related content →](<07_Related_content.md>) · section 6/7 of [Query Store hints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn about the Query Store hints feature, which can be used to shape query plans without changing application code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-hints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Query Store hints demo

The following walk-through of Query Store hints in Azure SQL Database uses an imported database via a BACPAC file (`.bacpac`). Learn how to import a new database to an Azure SQL Database server, see [Quickstart: Import a bacpac file to a database in Azure SQL Database or Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/database/database-import).

### B. Identify a query in Query Store

The following example queries [sys.query_store_query_text](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-query-text-transact-sql) and [sys.query_store_query](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-query-transact-sql) to return the `query_id` for an executed query text fragment.

In this demo, the query we're attempting to tune is in the `SalesLT` sample database:

```sql
SELECT * FROM SalesLT.Address as A
INNER JOIN SalesLT.CustomerAddress as CA
on A.AddressID = CA.AddressID
WHERE PostalCode = '98052' ORDER BY A.ModifiedDate DESC;
```

Query Store doesn't immediately reflect query data to its system views.

Identify the query in the Query Store system catalog views:

```sql
SELECT q.query_id, qt.query_sql_text
FROM sys.query_store_query_text qt
INNER JOIN sys.query_store_query q ON
    qt.query_text_id = q.query_text_id
WHERE query_sql_text like N'%PostalCode =%'
  AND query_sql_text not like N'%query_store%';
GO
```

In the following samples, the previous query example in the `SalesLT` database was identified as `query_id` 39.

Once identified, apply the hint to enforce a maximum memory grant size in percent of configured memory limit to the `query_id`:

```sql
EXEC sys.sp_query_store_set_hints @query_id= 39, @query_hints = N'OPTION(MAX_GRANT_PERCENT=10)';
```

You can also apply query hints with the following syntax, for example the option to force the [legacy cardinality estimator](<../../../03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/_index.md>):

```sql
EXEC sys.sp_query_store_set_hints @query_id= 39, @query_hints = N'OPTION(USE HINT(''FORCE_LEGACY_CARDINALITY_ESTIMATION''))';
```

You can apply multiple query hints with a comma-separated list:

```sql
EXEC sys.sp_query_store_set_hints @query_id= 39, @query_hints = N'OPTION(RECOMPILE, MAXDOP 1, USE HINT(''QUERY_OPTIMIZER_COMPATIBILITY_LEVEL_110''))';
```

Review the Query Store hint in place for `query_id` 39:

```sql
SELECT query_hint_id, query_id, query_hint_text, last_query_hint_failure_reason, last_query_hint_failure_reason_desc, query_hint_failure_count, source, source_desc
FROM sys.query_store_query_hints
WHERE query_id = 39;
```

Finally, remove the hint from `query_id` 39, using [sp_query_store_clear_hints](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-query-store-clear-hints-transact-sql).

```sql
EXEC sys.sp_query_store_clear_hints @query_id = 39;
```
