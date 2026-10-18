---
id: "TOOLS/Databricks/MS_Learn/21_Tables/archive_delta/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Archival support in Azure Databricks - Limitations

[← Show archived files](<05_Show_archived_files.md>) · [Change the lifecycle management transition rule →](<07_Change_the_lifecycle_management_tr.md>) · section 6/7 of [Archival support in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Archival support in Azure Databricks keeps Delta Lake table queries working when cloud lifecycle policies move older files to archival storage tiers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta](https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Archival support has these limitations:

- Archival support applies only to data files. If any files in the Delta transaction log (`_delta_log/` directory) are moved to an archived storage tier, the table becomes entirely inaccessible and all queries against the table fail. You must configure your cloud lifecycle policy so that the `_delta_log/` path is not included in archival. See [examples of S3 Lifecycle configurations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html).
- No support exists for lifecycle management policies that are not based on file creation time. This includes access-time-based policies and tag-based policies.
- You cannot use `DROP COLUMN` on a table with archived files.
- `REORG TABLE APPLY PURGE` makes a best-effort attempt, but only works on deletion vector files and referenced data files that are not archived. `PURGE` cannot delete archived deletion vector files.
- Extending the lifecycle management transition rule results in unexpected behavior. See [Extend the lifecycle management transition rule](#extend-rule).
- `LIMIT` queries on tables with archival support enabled do not trigger sampling for restored data. If a table's data is restored, most queries succeed when querying restored data, but a `LIMIT` query returns a `DELTA_ARCHIVED_FILES_IN_LIMIT` error. See [How does Azure Databricks sample for restored data?](#sampling).
