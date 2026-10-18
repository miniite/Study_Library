---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Pages_and_Extents"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Page and extent architecture guide

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - This guide describes the data structures used by pages and extents in the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This guide describes the structure of pages and extents, and the organization of pages and extents within data files.

A *page* is a fundamental unit of data storage in the Database Engine. The disk space allocated to a data file (.mdf or .ndf) in a database is logically divided into pages numbered contiguously from 0 to *n*. Disk I/O operations against data files are performed at the page level. That is, the Database Engine reads or writes whole data pages.

An *extent* is a collection of eight physically contiguous pages, used to manage pages efficiently. Every page belongs to an extent.

Transaction log files (.ldf) don't contain pages. They contain a series of log records which don't have a fixed size.

## Sections (read in order)

1. [Pages](<01_Pages.md>)
2. [Extents](<02_Extents.md>)
3. [System pages](<03_System_pages.md>)
4. [Related content](<04_Related_content.md>)
