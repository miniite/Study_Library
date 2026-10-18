---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized/04_Permanently_delete_records_from_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone materialized views - Permanently delete records from a materialized view with deletion vectors enabled

[← Refresh a materialized view](<03_Refresh_a_materialized_view.md>) · [Drop a materialized view →](<05_Drop_a_materialized_view.md>) · section 4/7 of [Use standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Create, refresh, and query standalone materialized views with `CREATE MATERIALIZED VIEW` to precompute results and speed up analytical queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Support for the `REORG` statement with materialized views is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Note

- Using a `REORG` statement with a materialized view requires Databricks Runtime 15.4 and above.
- Although you can use the `REORG` statement with any materialized view, it's only required when deleting records from a materialized view with [deletion vectors](<../../21_Tables/deletion_vectors.md>) enabled. The command has no effect when used with a materialized view without deletion vectors enabled.

To physically delete records from the underlying storage for a materialized view with deletion vectors enabled, such as for GDPR compliance, additional steps must be taken to ensure that a [VACUUM](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-vacuum) operation runs on the materialized view's data.

To physically delete records:

1. Run a `REORG` statement against the materialized view, specifying the `APPLY (PURGE)` parameter. For example `REORG TABLE <materialized-view-name> APPLY (PURGE);`. See [REORG TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-reorg-table).
2. Wait for the materialized view's data retention period to pass. The default data retention period is seven days, but it can be configured with the `delta.deletedFileRetentionDuration` table property. See [Configure data retention for time travel queries](<../../21_Tables/history/_index.md>).
3. `REFRESH` the materialized view. See [Refresh a materialized view](#mv-refresh). Within 24 hours of the `REFRESH` operation, pipeline maintenance tasks, including the `VACUUM` operation which is required to ensure records are permanently deleted, are run automatically.
