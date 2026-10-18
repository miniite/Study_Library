---
id: "TOOLS/Databricks/MS_Learn/21_Tables/vacuum/05_Cluster_size_recommendations_for_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remove unused data files with vacuum - Cluster size recommendations for vacuum

[← Purge metadata-only deletes to force data rewrite](<04_Purge_metadata_only_deletes_to_for.md>) · [Vacuum and low retention thresholds →](<06_Vacuum_and_low_retention_threshold.md>) · section 5/7 of [Remove unused data files with vacuum](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - `VACUUM` removes data files no longer referenced by a Delta Lake or Apache Iceberg table, reducing storage costs and ensuring deleted records are permanently purged. Predictive optimization runs `VACUUM` automatically for Unity Catalog managed tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To select the correct cluster size for `VACUUM`, consider that the operation occurs in two phases:

1. The job begins by using all available executor nodes to list files in the source directory in parallel. The job compares this list to all files currently referenced in the transaction log to identify files for deletion. The driver sits idle during this time.
2. The driver issues deletion commands for each file identified for deletion. Because file deletion is a driver-only operation, all operations occur in a single node while the worker nodes sit idle.

To optimize cost and performance, Databricks recommends the following, especially for long-running vacuum jobs:

- Run vacuum on a cluster with auto-scaling set for 1-4 workers, where each worker has 8 cores.
- Select a driver with between 8 and 32 cores. Increase the size of the driver to avoid out-of-memory (OOM) errors.

If `VACUUM` operations are regularly deleting more than 10 thousand files or taking over 30 minutes of processing time, you might want to increase either the size of the driver or the number of workers.

If you find that the slowdown occurs while identifying files to be removed, add more worker nodes. If the slowdown occurs while delete commands are running, try increasing the size of the driver.

## Recommended vacuum frequency

Databricks recommends regularly running `VACUUM` on all tables to reduce excess cloud data storage costs. The default retention threshold for vacuum is 7 days. Setting a higher threshold gives you access to a greater history for your table, but increases the number of data files stored and, as a result, increases storage costs from your cloud provider.
