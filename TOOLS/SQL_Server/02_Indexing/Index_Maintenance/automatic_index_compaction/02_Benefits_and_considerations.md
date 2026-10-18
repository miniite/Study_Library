---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/automatic_index_compaction/02_Benefits_and_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic index compaction - Benefits and considerations

[← Enable and disable](<01_Enable_and_disable.md>) · [How it works →](<03_How_it_works.md>) · section 2/8 of [Automatic index compaction](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Describes the automatic index compaction feature in the SQL Server database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Automatic index compaction provides the following benefits:

- You don't need to set up and maintain index maintenance jobs.
- It avoids high resource consumption by index maintenance jobs.
- It reduces the space growth that can occur when data in the database is modified.
- It improves query performance.
  - A query reading a compact index reads fewer pages and therefore requires less disk I/O, CPU, and memory.
  - A compact index is more likely to be selected to improve a query plan.

> **Important**
> Automatic compaction acts only on data pages that have rows recently modified by the `INSERT`, `UPDATE`, `DELETE`, or `MERGE` statements. As a result, the overhead of compaction is minimal compared to index rebuild or index reorganization, which process all pages.

While the overhead of the compaction process is minimal, it's not zero. When you enable automatic index compaction, consider:

- If the compaction process moves many rows, you might see an increase in the amount of transaction log write I/O and the size of transaction log backups.
- You might notice a small increase in CPU utilization when compaction occurs, within the low single-digit percent range. This increase isn't common.
- Similar to index reorganization, the compaction process acquires short-term exclusive (`X`) page locks to move rows from one page to another.
  - The concurrency impact is minimal. If a lock on a page can't be acquired immediately, the page is skipped to avoid blocking other queries and processes.
    - Queries might occasionally experience short-term (milliseconds) blocking. This blocking happens if a query tries to acquire a page or a row lock after the compaction process already took an exclusive short-term lock on the page, and isn't common.
