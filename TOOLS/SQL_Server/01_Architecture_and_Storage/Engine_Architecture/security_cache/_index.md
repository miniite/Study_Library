---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/security_cache"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/security-cache"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Security cache concepts

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/security-cache)

<!-- explainer:start -->
> **From Microsoft Learn** - Discover how the security cache in SQL Server and Azure SQL operates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/security-cache](https://learn.microsoft.com/en-us/sql/relational-databases/security-cache); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article explains how SQL Server uses a security cache to validate permissions a principal has to access securables.

## Sections (read in order)

1. [Purpose](<01_Purpose.md>)
2. [No cache workflow](<02_No_cache_workflow.md>)
3. [Security cache definition](<03_Security_cache_definition.md>)
4. [Known issues](<04_Known_issues.md>)
5. [Best practices](<05_Best_practices.md>)
