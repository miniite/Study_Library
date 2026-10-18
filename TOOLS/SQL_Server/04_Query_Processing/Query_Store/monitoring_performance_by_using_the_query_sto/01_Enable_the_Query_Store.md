---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/01_Enable_the_Query_Store"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor performance by using the Query Store - Enable the Query Store

[← overview](<_index.md>) · [Information in the Query Store →](<02_Information_in_the_Query_Store.md>) · section 1/7 of [Monitor performance by using the Query Store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Query Store provides insight on query plan choice and performance for SQL Server, Azure SQL Database, Azure SQL Managed Instance, and Azure Synapse Analytics. Query Store captures history of queries, plans, and runtime statistics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Query Store is enabled by default for new Azure SQL Database and Azure SQL Managed Instance databases.
- Query Store isn't enabled by default for SQL Server 2016 (13.x), SQL Server 2017 (14.x), SQL Server 2019 (15.x). It's enabled by default in the `READ_WRITE` mode for new databases starting with SQL Server 2022 (16.x). To enable features to better track performance history, troubleshoot query plan related issues, and enable new capabilities in SQL Server 2022 (16.x), we recommend enabling Query Store on all databases.
- Query Store isn't enabled by default for new Azure Synapse Analytics databases.

### Use the Query Store page in SQL Server Management Studio

1. In Object Explorer, right-click a database, and then select **Properties**.

   > **Note**
   > Requires at least version 16 of Management Studio.

1. In the **Database Properties** dialog box, select the **Query Store** page.

1. In the **Operation Mode (Requested)** box, select **Read Write**.

### Use Transact-SQL statements

Use the `ALTER DATABASE` statement to enable the Query Store for a given database. For example:

```sql
ALTER DATABASE <database_name>
SET QUERY_STORE = ON (OPERATION_MODE = READ_WRITE);
```

Options to configure the Query Store in Fabric SQL database with `ALTER DATABASE` are currently limited.

In Azure Synapse Analytics, enable the Query Store without additional options, for example:

```sql
ALTER DATABASE <database_name>
SET QUERY_STORE = ON;
```

For more syntax options related to the Query Store, see [ALTER DATABASE SET options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options).

> **Note**
> Query Store can't be enabled for the `master` or `tempdb` databases.

> **Important**
> For information on enabling Query Store and keeping it adjusted to your workload, refer to [Best Practice with the Query Store](<../best_practice_with_the_query_store/_index.md>).

<a id="About"></a>
