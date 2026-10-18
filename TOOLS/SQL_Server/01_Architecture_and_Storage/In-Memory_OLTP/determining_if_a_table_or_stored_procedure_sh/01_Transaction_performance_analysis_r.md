---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/determining_if_a_table_or_stored_procedure_sh/01_Transaction_performance_analysis_r"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/determining-if-a-table-or-stored-procedure-should-be-ported-to-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Determine if a table or stored procedure should be ported to In-Memory OLTP - Transaction performance analysis reports

[← overview](<_index.md>) · [Generate in-memory OLTP migration checklists →](<02_Generate_in_memory_OLTP_migration.md>) · section 1/2 of [Determine if a table or stored procedure should be ported to In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Use the Transaction Performance Analysis report in SQL Server Management Studio to evaluate whether In-Memory OLTP can improve database application performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/determining-if-a-table-or-stored-procedure-should-be-ported-to-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/determining-if-a-table-or-stored-procedure-should-be-ported-to-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can generate transaction performance analysis reports in **Object Explorer** by right-clicking on the database, selecting **Reports**, then **Standard Reports**, and then **Transaction Performance Analysis Overview**. The database needs to have an active workload, or a recent run of a workload, in order to generate a meaningful analysis report.

### Tables

The details report for a table consists of three sections:

- **Scan Statistics section**

  This section includes a single table that shows the statistics that are collected about scans on the database table. The columns are:

  - **Percent of total accesses**. The percentage of scans and seeks on this table with respect to the activity of the entire database. The higher this percentage, the more heavily used the table is compared to other tables in the database.

  - **Lookup Statistics/Range Scan Statistics**. This column records the number of point lookups and range scans (index scans and table scans) conducted on the table during profiling. Average per transaction is an estimate.

- **Contention Statistics section**

  This section includes a table that shows contention on the database table. For more information regarding database latches and locks, see [Transaction locking and row versioning guide](<../../../05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>). The columns are as follows:

  - **Percent of total waits**. The percentage of latch and lock waits on this database table compared to activity of the database. The higher this percentage, the more heavily used the table is compared to other tables in the database.

  - **Latch Statistics**. These columns record the number of latch waits for queries involving this table. For information on latches, see [how SQL Server uses latches](<../../../05_Concurrency/Latches/diagnose_resolve_latch_contention/02_How_does_SQL_Server_use_latches.md#how-does-sql-server-use-latches>), The higher this number, the more latch contention on the table.

  - **Lock Statistics**. This group of columns record the number of page lock acquisitions and waits for queries for this table. For more information on locks, see [Lock granularity and hierarchies](<../../../05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/04_Lock_granularity_and_hierarchies.md#lock-granularity-and-hierarchies>). The more waits, the more lock contention on the table.

- **Migration Difficulties section**

  This section includes a table that shows the difficulty of converting this database table to a memory-optimized table. A higher difficulty rating indicates more difficulty to convert the table. To see details to convert this database table, use the Memory Optimization Advisor.

The process gathers and aggregates scan and contention statistics on the table details report from [sys.dm_db_index_operational_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-index-operational-stats-transact-sql).

### Stored procedures

Consider migrating stored procedures that have a high ratio of CPU time to elapsed time. The report shows all table references because natively compiled stored procedures can only reference memory-optimized tables, which can add to the migration cost.

The details report for a stored procedure consists of two sections:

- **Execution Statistics section**

  This section includes a table that shows the statistics collected about the stored procedure's executions. The columns are as follows:

  - **Cached Time**. The time this execution plan is cached. If the stored procedure drops out of the plan cache and re-enters, you see times for each cache.

  - **Total CPU Time**. The total CPU time the stored procedure consumed during profiling. The higher this number, the more CPU the stored procedure used.

  - **Total Execution Time**. The total amount of execution time the stored procedure used during profiling. The higher the difference between this number and the CPU time, the less efficiently the stored procedure is using the CPU.

  - **Total Cache Missed**. The number of cache misses (reads from physical storage) that the stored procedure's executions caused during profiling.

  - **Execution Count**. The number of times this stored procedure executed during profiling.

- **Table References section**

  This section includes a table that shows the tables to which this stored procedure refers. Before converting the stored procedure into a natively compiled stored procedure, convert all these tables to memory-optimized tables. These tables must stay on the same server and database.

The Execution Statistics on the stored procedure details report is gathered and aggregated from `sys.dm_exec_procedure_stats` (Transact-SQL). The references come from `sys.sql_expression_dependencies` (Transact-SQL).

For details about how to convert a stored procedure to a natively compiled stored procedure, use the Native Compilation Advisor.

<a id="generating-in-memory-oltp-migration-checklists"></a>
