---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator/cardinality_estimation_sql_server/03_Use_extended_events_to_assess_the"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality Estimation (SQL Server) - Use extended events to assess the CE version

[← Use Query Store to assess the CE version](<02_Use_Query_Store_to_assess_the_CE_v.md>) · [Steps to assess the CE version →](<04_Steps_to_assess_the_CE_version.md>) · section 3/8 of [Cardinality Estimation (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - The SQL Server Query Optimizer selects query plans that have the lowest estimated processing cost, which it determines based on rows processed and a cost model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/cardinality-estimation-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Another option for tracking the cardinality estimation process is to use the extended event named `query_optimizer_estimate_cardinality`. The following Transact-SQL code sample runs on SQL Server. It writes a .xel file to `C:\Temp\` (although you can change the path). When you open the .xel file in Management Studio, its detailed information is displayed in a user friendly manner.

```sql
DROP EVENT SESSION Test_the_CE_qoec_1 ON SERVER;
go

CREATE EVENT SESSION Test_the_CE_qoec_1
ON SERVER
ADD EVENT sqlserver.query_optimizer_estimate_cardinality
 (
 ACTION (sqlserver.sql_text)
  WHERE (
  sql_text LIKE '%yourTable%'
  and sql_text LIKE '%SUM(%'
  )
 )
ADD TARGET package0.asynchronous_file_target
 (SET
  filename = 'c:\temp\xe_qoec_1.xel',
  metadatafile = 'c:\temp\xe_qoec_1.xem'
 );
GO

ALTER EVENT SESSION Test_the_CE_qoec_1
ON SERVER
STATE = START;  --STOP;
GO
```

> **Note**
> The event `sqlserver.query_optimizer_estimate_cardinality` isn't available for Azure SQL Database.

For information about extended events as tailored for SQL Database, see [Extended events in SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/xevent-db-diff-from-svr).
