---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/streaming/04_Permanently_delete_records_from_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone streaming tables - Permanently delete records from a streaming table

[← Control access to streaming tables](<03_Control_access_to_streaming_tables.md>) · [Monitor runs using query history →](<05_Monitor_runs_using_query_history.md>) · section 4/5 of [Use standalone streaming tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Create, refresh, and monitor standalone streaming tables with `CREATE OR REFRESH STREAMING TABLE`, including Auto Loader ingestion and AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Support for the `REORG` statement with streaming tables is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Note

- Using a `REORG` statement with a streaming table requires Databricks Runtime 15.4 and above.
- Although you can use the `REORG` statement with any streaming table, it's only required when deleting records from a streaming table with [deletion vectors](<../../21_Tables/deletion_vectors.md>) enabled. The command has no effect when used with a streaming table without deletion vectors enabled.

To physically delete records from the underlying storage for a streaming table with deletion vectors enabled, such as for GDPR compliance, additional steps must be taken to ensure that a [VACUUM](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-vacuum) operation runs on the streaming table's data.

To physically delete records from underlying storage:

1. Update records or delete records from the streaming table.
2. Run a `REORG` statement against the streaming table, specifying the `APPLY (PURGE)` parameter. For example `REORG TABLE <streaming-table-name> APPLY (PURGE);`.
3. Wait for the streaming table's data retention period to pass. The default data retention period is seven days, but it can be configured with the `delta.deletedFileRetentionDuration` table property. See [Configure data retention for time travel queries](<../../21_Tables/history/_index.md>).
4. `REFRESH` the streaming table. See [Refresh a streaming table](#refresh). Within 24 hours of the `REFRESH` operation, pipeline maintenance tasks, including the `VACUUM` operation which is required to ensure records are permanently deleted, are run automatically.
