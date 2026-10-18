---
id: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/showplan_logical_and_physical_operators_refer"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Execution_Plans"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Logical and physical showplan operator reference

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the logical and physical operators for XML and graphical showplans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference](https://learn.microsoft.com/en-us/sql/relational-databases/showplan-logical-and-physical-operators-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Operators describe how the SQL Server Database Engine runs a query. The Query Optimizer uses operators to build a query plan to create the result or perform the operation specified in the query. The query plan is a tree consisting of physical operators. The leftmost operator is the root, which drives overall execution. For a `SELECT` statement, the root typically returns a result set to the client. For data modification statements (`INSERT`, `UPDATE`, `DELETE`, `MERGE`) or statements like `SELECT...INTO`, the root drives the modification and might not return rows. Operators with no inputs, at the far right of the tree, are leaf nodes that typically read data from storage. Intermediate operators transform, filter, or join data as it flows from right to left through the plan.

You can view the query plan by using the `SET SHOWPLAN` statements, the graphical execution plan options in SQL Server Management Studio, or the Extended Events showplan events.

## Sections (read in order)

1. [Operator types](<01_Operator_types.md>)
2. [Rebinds, rewinds, and end-of-scans](<02_Rebinds_rewinds_and_end_of_scans.md>)
3. [Operator descriptions](<03_Operator_descriptions.md>)
