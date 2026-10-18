---
id: "TOOLS/SQL_Server/05_Concurrency/Deadlocks/sql_server_deadlocks_guide"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Deadlocks"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deadlocks guide

**Learn page, split into 12 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about deadlocks in the SQL Server Database Engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article discusses deadlocks in the Database Engine in depth. Deadlocks are caused by competing, concurrent locks in the database, often in multi-step transactions. For more information about transactions and locks, see [Transaction locking and row versioning guide](<../../Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/_index.md>).

For more specific information on identification and prevention of deadlocks in Azure SQL Database and SQL database in Fabric, see [Analyze and prevent deadlocks in Azure SQL Database and SQL database in Fabric](https://learn.microsoft.com/en-us/azure/azure-sql/database/analyze-prevent-deadlocks).

<a id="deadlocks"></a>

## Sections (read in order)

1. [Understand deadlocks](<01_Understand_deadlocks.md>)
2. [Resources that can deadlock](<02_Resources_that_can_deadlock.md>)
3. [Deadlock detection](<03_Deadlock_detection.md>)
4. [Deadlock information tools](<04_Deadlock_information_tools.md>)
5. [Deadlock information tools - Deadlock extended event](<05_Deadlock_information_tools_Deadloc.md>)
6. [Deadlock information tools - Trace flag 1204 and trace flag 1222](<06_Deadlock_information_tools_Trace_f.md>)
7. [Deadlock information tools - Profiler deadlock graph event](<07_Deadlock_information_tools_Profile.md>)
8. [Handle deadlocks](<08_Handle_deadlocks.md>)
9. [Minimize deadlocks](<09_Minimize_deadlocks.md>)
10. [Cause a deadlock](<10_Cause_a_deadlock.md>)
11. [Optimized locking and deadlocks](<11_Optimized_locking_and_deadlocks.md>)
12. [Related content](<12_Related_content.md>)
