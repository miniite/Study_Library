---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg_reads/08_VACUUM_and_Iceberg_metadata_cleanu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read Delta Lake tables with Iceberg clients - VACUUM and Iceberg metadata cleanup

[← Read Iceberg using a metadata JSON path](<07_Read_Iceberg_using_a_metadata_JSON.md>) · [Limitations →](<09_Limitations.md>) · section 8/9 of [Read Delta Lake tables with Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Delta Lake tables on Azure Databricks can generate Iceberg metadata automatically, allowing Iceberg clients to read Delta Lake data without rewriting files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On Delta Lake tables with Iceberg reads enabled, Iceberg metadata accumulates in the `metadata/` directory as the table changes. `OPTIMIZE` and conversion to Iceberg operations don't delete the metadata for older table versions. Only `VACUUM` removes it.

Available in Databricks Runtime 17.2 and above, `VACUUM` deletes untracked files in the `metadata/` directory while keeping the Iceberg metadata that clients need to read current table versions. This cleanup runs in `FULL` mode, which is the default for `VACUUM`.

To clean up metadata for older table versions, run `VACUUM` after the `delta.deletedFileRetentionDuration` retention period has elapsed:

```sql
VACUUM table_name FULL
```

See [Full versus lite mode](<../vacuum/_index.md>) for more about vacuum modes and [Configure data retention for time travel queries](<../history/_index.md>) for more about the retention period.

If [predictive optimization](<../predictive_optimization/_index.md>) is enabled, Databricks automatically handles this cleanup, so you don't need to run `VACUUM` manually for Iceberg metadata cleanup.
