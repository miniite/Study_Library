---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/automatic_index_compaction/07_Frequently_asked_questions_FAQ"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic index compaction - Frequently asked questions (FAQ)

[← Monitor automatic index compaction](<06_Monitor_automatic_index_compaction.md>) · [Examples →](<08_Examples.md>) · section 7/8 of [Automatic index compaction](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Describes the automatic index compaction feature in the SQL Server database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/automatic-index-compaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section answers common questions about automatic index compaction.

### Is a restart or an exclusive database access required to enable or disable auto compaction?

No. Compaction starts or stops within minutes after executing the `ALTER DATABASE ... SET AUTOMATIC_INDEX_COMPACTION = ...` command.

### How does it change query performance?

Queries tend to run faster and use less disk I/O, memory, and CPU. This improvement is most noticeable in workloads with significant write activity that would otherwise cause index bloat.

### How does it change the consumption of storage space?

Compaction reduces the growth of used space within data files. However, unlike [database shrink](https://learn.microsoft.com/en-us/sql/relational-databases/databases/shrink-a-database), it doesn't reduce the allocated size of data files.

### Is there an overhead?

For most workloads, the overhead isn't noticeable. For write-intensive workloads, you might notice an increase in the transaction log I/O and in the size of transaction log backups.

### Can it cause blocking?

Blocking due to automatic compaction is unlikely. If any blocking occurs, it's short-term and transient (milliseconds).

If a query is blocked, check the command of the head blocker in [sys.dm_exec_requests](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-requests-transact-sql). Auto compaction might be blocking queries if the command is `VERSION_CLEANER_MAIN` or `VERSION_CLEANER_WORKER`.

### Does it honor the fill factor?

Auto compaction doesn't fill the free page space reserved by [fill factor](<../../../01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/specify_fill_factor_for_an_index.md>). However, if that reserved space is already filled by the previous data modifications, then compaction doesn't currently free it up.

### Does it work if an index uses row or page compression?

Yes. Automatic compaction removes empty space from pages in an index. It doesn't matter if the data on pages is compressed or not.

### How is it different from ghost cleanup?

Ghost cleanup removes soft-deleted rows from pages, which leaves empty space on a page. Automatic compaction removes empty space on pages by consolidating data on fewer pages.

### What happens if I run an index rebuild or an index reorganization while auto compaction is enabled?

Auto compaction skips indexes that are being rebuilt or reorganized, including the indexes in the middle of paused resumable index operations.

### Can auto compaction prevent a serverless database from auto-pausing?

No. Indexes that remain eligible for auto compaction when a database pauses are compacted after the database resumes. Auto index compaction doesn't resume a paused serverless database. For more information, see [Auto-pause and auto-resume](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview#auto-pause-and-auto-resume).

### I deleted a lot of data and then enabled auto compaction, but page density remains low. Why?

Auto compaction acts only on pages that are modified while the feature is enabled. To ensure that indexes are automatically compacted after data deletion, enable auto compaction first and then delete data.
