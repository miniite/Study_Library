---
id: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/optimized_locking"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Optimized_Locking"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimized locking

**Learn page, split into 9 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the optimized locking enhancement to the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2025 (17.x) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Optimized locking offers an improved transaction locking mechanism to reduce lock blocking and lock memory consumption for concurrent transactions.

## Sections (read in order)

1. [What is optimized locking?](<01_What_is_optimized_locking.md>)
2. [Availability](<02_Availability.md>)
3. [Enable and disable](<03_Enable_and_disable.md>)
4. [Locking overview](<04_Locking_overview.md>)
5. [Transaction ID (TID) locking](<05_Transaction_ID_TID_locking.md>)
6. [Lock after qualification (LAQ)](<06_Lock_after_qualification_LAQ.md>)
7. [Diagnostic additions for optimized locking](<07_Diagnostic_additions_for_optimized.md>)
8. [Best practices with optimized locking](<08_Best_practices_with_optimized_lock.md>)
9. [Frequently asked questions (FAQ)](<09_Frequently_asked_questions_FAQ.md>)
