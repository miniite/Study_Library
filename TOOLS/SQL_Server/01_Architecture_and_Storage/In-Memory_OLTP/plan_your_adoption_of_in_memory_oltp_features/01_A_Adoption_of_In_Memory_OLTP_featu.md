---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/plan_your_adoption_of_in_memory_oltp_features/01_A_Adoption_of_In_Memory_OLTP_featu"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan your adoption of In-Memory OLTP Features in SQL Server - A. Adoption of In-Memory OLTP features

[← overview](<_index.md>) · [B. Unsupported features →](<02_B_Unsupported_features.md>) · section 1/6 of [Plan your adoption of In-Memory OLTP Features in SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how the adoption of In-Memory OLTP features in SQL Server affects other aspects of your business system.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following subsections discuss factors you must consider when you plan to adopt and implement In-Memory features. 

### A.1 Prerequisites

One prerequisite for using the In-Memory features can involve the edition or service tier of the SQL product. For this and other prerequisites, see:

- [Requirements for Using Memory-Optimized Tables](<../requirements_for_using_memory_optimized_table.md>)
- [Editions and supported features of SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-latest)
- [SQL Database pricing tier recommendations](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tiers-vcore)

### A.2 Forecast the amount of active memory

Does your system have enough active memory to support a new memory-optimized table?

#### Microsoft SQL Server

A memory-optimized table that contains 200 GB of data requires more than 200 GB of active memory be dedicated to its support. Before you implement a memory-optimized table containing a large amount of data, you must forecast the amount of additional active memory you might need to add to your server computer. For estimation guidance, see:

- [Estimate Memory Requirements for Memory-Optimized Tables](<../estimate_memory_requirements_for_memory_optim/_index.md>)

Similar guidance is available for Azure SQL Managed Instance:

- [Monitor In-Memory OLTP storage in Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/in-memory-oltp-monitor-space?view=azuresql-mi&preserve-view=true)

#### Azure SQL Database

For a database hosted in the Azure SQL Database cloud service, your chosen service tier affects the amount of active memory your database is allowed to consume. You should plan to monitor the memory usage of your database by using an alert. For details, see:

- Review the In-Memory OLTP Storage limits for your [Pricing Tier](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-purchase-models)
- [Monitor In-Memory OLTP storage in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/in-memory-oltp-monitor-space?view=azuresql-db&preserve-view=true)

#### Memory-optimized table variables

A table variable which is declared to be memory-optimized is sometimes preferable to a traditional #TempTable that resides in the `tempdb` database. Table variables can provide performance gains without using significant amounts of active memory.

### A.3 Table must be offline to convert to memory-optimized

Some ALTER TABLE functionality is available for memory-optimized tables. But you cannot issue an ALTER TABLE statement to convert a disk-based table into a memory-optimized table. Instead you must use a more manual set of steps. What follows are various ways you can convert your disk-based table to be memory-optimized.

#### Manual scripting

One way to convert your disk-based table to a memory-optimized table is to code the necessary Transact-SQL steps yourself.

1. Suspend application activity.

2. Take a full backup.

3. Rename your disk-based table.

4. Issue a CREATE TABLE statement to create your new memory-optimized table.

5. INSERT INTO your memory-optimized table with a sub-SELECT from the disk-based table.

6. DROP your disk-based table.

7. Take another full backup.

8. Resume application activity.

#### Memory Optimization Advisor

The Memory Optimization Advisor tool can generate a script to help implement the conversion of a disk-based table to a memory-optimized table. The tool is installed as part of SQL Server Data Tools (SSDT).

- [Memory Optimization Advisor](<../memory_optimization_advisor.md>)
- [Download SQL Server Data Tools (SSDT)](https://learn.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt)

#### .dacpac file

You can update your database in-place by using a .dacpac file, managed by SSDT. In SSDT, you can specify changes to the schema that is encoded in the .dacpac file.

You work with .dacpac files in the context of a Visual Studio project of type *Database*.

- [Data-tier Applications](https://learn.microsoft.com/en-us/sql/relational-databases/data-tier-applications/data-tier-applications) and .dacpac files

### A.4 Guidance for whether In-Memory OLTP features are right for your application

For guidance on whether In-Memory OLTP features can improve the performance of your particular application, see:

- [In-Memory OLTP (In-Memory Optimization)](<../overview_and_usage_scenarios/_index.md>)
