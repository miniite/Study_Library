---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_overview"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes: overview

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - An overview on columnstore indexes. Columnstore indexes are the standard for storing and querying large data warehousing fact tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Columnstore indexes are the standard for storing and querying large data warehousing fact tables. This index uses column-based data storage and query processing to achieve gains up to 10 times the query performance in your data warehouse over traditional row-oriented storage. You can also achieve gains up to 10 times the data compression over the uncompressed data size. Beginning with SQL Server 2016 (13.x) SP1, columnstore indexes enable operational analytics: the ability to run performant real-time analytics on a transactional workload.

Learn about a related scenario:

- [Columnstore indexes in data warehousing](<../columnstore_indexes_data_warehouse.md>)
- [Get started with columnstore for real-time operational analytics](<../get_started_with_columnstore_for_real_time_op/_index.md>)

## Sections (read in order)

1. [What is a columnstore index?](<01_What_is_a_columnstore_index.md>)
2. [Why should I use a columnstore index?](<02_Why_should_I_use_a_columnstore_ind.md>)
3. [When should I use a columnstore index?](<03_When_should_I_use_a_columnstore_in.md>)
4. [Ordered columnstore indexes](<04_Ordered_columnstore_indexes.md>)
5. [Metadata](<05_Metadata.md>)
6. [Related tasks](<06_Related_tasks.md>)
7. [Related content](<07_Related_content.md>)
