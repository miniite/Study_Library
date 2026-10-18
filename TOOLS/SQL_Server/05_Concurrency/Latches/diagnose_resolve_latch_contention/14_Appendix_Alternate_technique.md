---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/14_Appendix_Alternate_technique"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - Appendix: Alternate technique

[← Walkthrough: Diagnose a latch contention](<13_Walkthrough_Diagnose_a_latch_conte.md>) · [Appendix: SQL Server latch contention scripts →](<15_Appendix_SQL_Server_latch_contenti.md>) · section 14/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

One possible strategy for avoiding excessive page latch contention is to pad rows with a **char** column to ensure that each row uses a full page. This strategy is an option when the overall data size is small and you need to address `EX` page latch contention caused by the following combination of factors:

- Small row size
- Shallow B-tree
- Access pattern with a high rate of random insert, select, update, and delete operations
- Small tables, such as temporary queue tables

By padding rows to occupy a full page you require SQL to allocate more pages, making more pages available for inserts and reducing `EX` page latch contention.

<a id="padding-rows-to-ensure-each-row-occupies-a-full-page"></a>

### Pad rows to ensure each row occupies a full page

A script similar to the following can be used to pad rows to occupy an entire page:

```sql
ALTER TABLE mytable ADD Padding CHAR(5000) NOT NULL DEFAULT ('X');
```

> **Note**
> Use the smallest char possible that forces one row per page to reduce the extra CPU requirements for the padding value and the extra space required to log the row. Every byte counts in a high performance system.

This technique is explained for completeness; in practice SQLCAT has only used this on a small table with 10,000 rows in a single performance engagement. This technique has a limited application because it increases memory pressure on SQL Server for large tables and can result in non-buffer latch contention on non-leaf pages. The extra memory pressure can be a significant limiting factor for application of this technique. With the amount of memory available in a modern server, a large proportion of the working set for OLTP workloads is typically held in memory. When the data set increases to a size that it no longer fits in memory, a significant drop-off in performance occurs. Therefore, this technique is something that is only applicable to small tables. This technique isn't used by SQLCAT for scenarios such as last page/trailing page insert contention for large tables.

> **Important**
> Employing this strategy can cause a large number of waits on the `ACCESS_METHODS_HOBT_VIRTUAL_ROOT` latch type because this strategy can lead to a large number of page splits occurring in the non-leaf levels of the B-tree. If this occurs, SQL Server must acquire shared (`SH`) latches at all levels followed by exclusive (`EX`) latches on pages in the B-tree where a page split is possible. Check the `sys.dm_os_latch_stats` DMV for a high number of waits on the `ACCESS_METHODS_HOBT_VIRTUAL_ROOT` latch type after padding rows.
