---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/determining_if_a_table_or_stored_procedure_sh"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/determining-if-a-table-or-stored-procedure-should-be-ported-to-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Determine if a table or stored procedure should be ported to In-Memory OLTP

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/determining-if-a-table-or-stored-procedure-should-be-ported-to-in-memory-oltp)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Transaction Performance Analysis report in SQL Server Management Studio to evaluate whether In-Memory OLTP can improve database application performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/determining-if-a-table-or-stored-procedure-should-be-ported-to-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/determining-if-a-table-or-stored-procedure-should-be-ported-to-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The Transaction Performance Analysis report in SQL Server Management Studio helps you evaluate if In-Memory OLTP can improve your database application's performance. The report also indicates how much work you must do to enable In-Memory OLTP in your application. After you identify a disk-based table to port to In-Memory OLTP, use the [Memory Optimization Advisor](<../memory_optimization_advisor.md>) to help you migrate the table. Similarly, the [Native Compilation Advisor](<../native_compilation_advisor.md>) helps you port a stored procedure to a natively compiled stored procedure. For information about migration methodologies, see [In-Memory OLTP - Common Workload Patterns and Migration Considerations](https://learn.microsoft.com/en-us/previous-versions/dn673538(v=msdn.10)).

The Transaction Performance Analysis report runs directly against the production database, or a test database with an active workload that's similar to the production workload.

The report and migration advisors help you accomplish the following tasks:

- Analyze your workload to determine hot spots where In-Memory OLTP can potentially help to improve performance. The Transaction Performance Analysis report recommends tables and stored procedures that benefit most from conversion to In-Memory OLTP.

- Help you plan and execute your migration to In-Memory OLTP. The migration path from a disk based table to a memory-optimized table can be time consuming. The Memory-Optimization Advisor helps you identify the incompatibilities in your table that you must remove before moving the table to In-Memory OLTP. The Memory-Optimization Advisor also helps you understand the effect that the migration of a table to a memory-optimized table can have on your application.

  You can see if your application benefits from In-Memory OLTP, when you want to plan your migration to In-Memory OLTP, and whenever you work to migrate some of your tables and stored procedures to In-Memory OLTP.

  > **Important**
  > The performance of a database system depends on several factors, not all of which the transaction performance collector can observe and measure. Therefore, the transaction performance analysis report doesn't guarantee actual performance gains match its predictions, if any predictions are made.

The Transaction Performance Analysis report and the migration advisors are installed as part of SQL Server Management Studio (SSMS) when you select **Management Tools-Basic** or **Management Tools-Advanced** when you install SQL Server, or when you install [SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/install/install).

## Sections (read in order)

1. [Transaction performance analysis reports](<01_Transaction_performance_analysis_r.md>)
2. [Generate in-memory OLTP migration checklists](<02_Generate_in_memory_OLTP_migration.md>)
