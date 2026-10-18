---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide

**Learn page, split into 32 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

In any database, mismanagement of transactions often leads to contention and performance problems in systems that have many users. As the number of users that access the data increases, it becomes important to have applications that use transactions efficiently. This guide describes locking and row versioning mechanisms the Database Engine uses to ensure the integrity of each transaction and provides information on how applications can control transactions efficiently.

> **Note**
> **Optimized locking** is a Database Engine feature introduced in 2023 that drastically reduces lock memory, and the number of locks required for concurrent writes. This article is updated to describe the Database Engine behavior with and without optimized locking.
>  
> - For more information and to learn where optimized locking is available, see [Optimized locking](<../../Optimized_Locking/optimized_locking/_index.md>).
> - To determine if optimized locking is enabled on your database, see [Is optimized locking enabled?](<../../Optimized_Locking/optimized_locking/03_Enable_and_disable.md#is-optimized-locking-enabled>)
>  
> Optimized locking introduces significant changes to some sections of this article, including:
> - [Locking in the Database Engine](#lock_engine)
> - [Delete operation](#delete-operation)
> - [Insert operation](#insert-operation)
> - [Lock escalation](#lock-escalation)
> - [Reduce locking and escalation](#reducing-locking-and-escalation)
> - [Behavior when modifying data](#behavior-when-modifying-data)
> - [Behavior in summary](#behavior-in-summary)
> - [Locking hints](#locking-hints)

<a id="Basics"></a>

## Sections (read in order)

1. [Transaction basics](<01_Transaction_basics.md>)
2. [Locking and row versioning basics](<02_Locking_and_row_versioning_basics.md>)
3. [Locking in the Database Engine](<03_Locking_in_the_Database_Engine.md>)
4. [Lock granularity and hierarchies](<04_Lock_granularity_and_hierarchies.md>)
5. [Lock modes](<05_Lock_modes.md>)
6. [Lock compatibility](<06_Lock_compatibility.md>)
7. [Key-range locking](<07_Key_range_locking.md>)
8. [Lock escalation](<08_Lock_escalation.md>)
9. [Lock escalation without optimized locking](<09_Lock_escalation_without_optimized.md>)
10. [Lock escalation with optimized locking](<10_Lock_escalation_with_optimized_loc.md>)
11. [Lock escalation with optimized locking - Lock escalation thresholds](<11_Lock_escalation_with_optimized_loc.md>)
12. [Lock escalation with optimized locking - Escalation threshold for a Transact-SQL statement](<12_Lock_escalation_with_optimized_loc.md>)
13. [Lock escalation with optimized locking - Escalation threshold for an instance of the Database Engine](<13_Lock_escalation_with_optimized_loc.md>)
14. [Lock escalation with optimized locking - Lock escalation with mixed lock types](<14_Lock_escalation_with_optimized_loc.md>)
15. [Lock escalation with optimized locking - Reduce locking and lock escalation](<15_Lock_escalation_with_optimized_loc.md>)
16. [Lock escalation with optimized locking - Monitor lock escalation](<16_Lock_escalation_with_optimized_loc.md>)
17. [Dynamic locking](<17_Dynamic_locking.md>)
18. [Lock partitioning](<18_Lock_partitioning.md>)
19. [Row versioning-based isolation levels in the Database Engine](<19_Row_versioning_based_isolation_lev.md>)
20. [Row versioning-based isolation levels in the Database Engine - Behavior when reading data](<20_Row_versioning_based_isolation_lev.md>)
21. [Row versioning-based isolation levels in the Database Engine - Behavior when modifying data](<21_Row_versioning_based_isolation_lev.md>)
22. [Row versioning-based isolation levels in the Database Engine - Behavior in summary](<22_Row_versioning_based_isolation_lev.md>)
23. [Row versioning-based isolation levels in the Database Engine - Row versioning resource usage](<23_Row_versioning_based_isolation_lev.md>)
24. [Row versioning-based isolation levels in the Database Engine - Row versioning-based isolation level example](<24_Row_versioning_based_isolation_lev.md>)
25. [Row versioning-based isolation levels in the Database Engine - Enable row versioning-based isolation levels](<25_Row_versioning_based_isolation_lev.md>)
26. [Row versioning-based isolation levels in the Database Engine - Use row versioning-based isolation levels](<26_Row_versioning_based_isolation_lev.md>)
27. [Customize locking and row versioning](<27_Customize_locking_and_row_versioni.md>)
28. [Advanced transaction information - Outer and inner transactions](<28_Advanced_transaction_information_O.md>)
29. [Advanced transaction information - Use bound sessions](<29_Advanced_transaction_information_U.md>)
30. [Advanced transaction information - Code efficient transactions](<30_Advanced_transaction_information_C.md>)
31. [Advanced transaction information - Manage long-running transactions](<31_Advanced_transaction_information_M.md>)
32. [Deadlocks](<32_Deadlocks.md>)
