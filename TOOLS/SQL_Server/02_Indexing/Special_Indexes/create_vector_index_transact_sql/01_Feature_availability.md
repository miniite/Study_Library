---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/01_Feature_availability"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE VECTOR INDEX (Transact-SQL) - Feature availability

[← overview](<_index.md>) · [Arguments →](<02_Arguments.md>) · section 1/8 of [CREATE VECTOR INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - CREATE VECTOR INDEX creates an index on vector data to allow approximate nearest neighbor search.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-vector-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Vector index and `VECTOR_SEARCH` are generally available (GA) in Azure SQL Database, SQL database in Microsoft Fabric, and Azure SQL Managed Instance with the **Always-up-to-date** [update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy). 
- Vector index and `VECTOR_SEARCH` are preview features in SQL Server 2025 (17.x) and in Azure SQL Managed Instance with the **SQL Server 2025** update policy.

> **Warning**
> **Deprecation notice**: Vector indexes created by using an earlier data structure are supported in the current release but will be retired in a future version. To ensure future compatibility and access to the latest vector search capabilities, migrate existing vector indexes by using the steps in the [Migrating from earlier vector index versions](#migrating-from-earlier-vector-index-versions) section.

## SQL Server 2025 preview feature

In SQL Server 2025 and Azure SQL Managed Instance in the **SQL Server 2025** [update policy](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/update-policy?view=azuresql-mi&preserve-view=true), vector indexes and the `VECTOR_SEARCH` function are in preview and subject to change. To use this feature, you must enable the `PREVIEW_FEATURES` [database scoped configuration](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql).

Check the [current limitations](#limitations-and-considerations) before using it.

> **Note**
> The latest version of vector indexes is available in Azure SQL Database, SQL database in Microsoft Fabric, and Azure SQL Managed Instance with the **Always-up-to-date** update policy.

## Syntax

![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

```syntaxsql
CREATE VECTOR INDEX index_name
ON object ( vector_column )
[ WITH (
    [ , ] METRIC = { 'cosine' | 'dot' | 'euclidean' }
    [ [ , ] TYPE = 'DiskANN' ]
    [ [ , ] MAXDOP = max_degree_of_parallelism ]
) ]
[ ON { filegroup_name | "default" } ]
[;]
```
