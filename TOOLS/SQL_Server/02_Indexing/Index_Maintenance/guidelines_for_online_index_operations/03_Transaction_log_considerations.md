---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/guidelines_for_online_index_operations/03_Transaction_log_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guidelines for online index operations - Transaction log considerations

[← Performance considerations](<02_Performance_considerations.md>) · [Resumable index considerations →](<04_Resumable_index_considerations.md>) · section 3/5 of [Guidelines for online index operations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Guidelines for online index operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/guidelines-for-online-index-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Large-scale index operations performed offline or online can generate large amounts of transaction log. This is because both offline and online index rebuild operations are fully logged. To make sure that the index operation can be rolled back, the transaction log can't be truncated until the index operation is completed; however, the log can be backed up during the index operation.

Therefore, the transaction log must have sufficient space to store both the index operation transactions and any concurrent user transactions during the index operation. For more information, see [Transaction log disk space for index operations](<../transaction_log_disk_space_for_index_operatio.md>).

Online index operations don't cause high transaction log growth if [accelerated database recovery (ADR)](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-concepts) is enabled.

## Persistent version store considerations

If ADR is enabled, creating, or rebuilding a large index online can substantially increase the size of persistent version store (PVS) while the index operation is in progress. Ensure that the database has sufficient free space for PVS to grow. For more information, see [Monitor and troubleshoot accelerated database recovery](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-troubleshoot).
