---
id: "TOOLS/Databricks/MS_Learn/21_Tables/vacuum"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remove unused data files with vacuum

**Learn page, split into 7 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum)

<!-- explainer:start -->
> **From Microsoft Learn** - `VACUUM` removes data files no longer referenced by a Delta Lake or Apache Iceberg table, reducing storage costs and ensuring deleted records are permanently purged. Predictive optimization runs `VACUUM` automatically for Unity Catalog managed tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/vacuum); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Remove data files no longer referenced by a table that are older than the retention threshold by running the `VACUUM` command on the table. Running `VACUUM` regularly is important for cost and compliance because of the following considerations:

- Deleting unused data files reduces cloud storage costs.
- Data files removed by `VACUUM` might contain records that have been modified or deleted. Permanently removing these files from cloud storage ensures these records are no longer accessible.

On tables with Iceberg reads enabled, `VACUUM` also cleans up Iceberg metadata for older table versions. See [VACUUM and Iceberg metadata cleanup](<../iceberg_reads/_index.md>).

Predictive optimization automatically runs `VACUUM` on Unity Catalog managed tables. Databricks recommends enabling predictive optimizations for all Unity Catalog managed tables to simplify data maintenance and reduce storage costs. See [Predictive optimization for Unity Catalog managed tables](<../predictive_optimization/_index.md>).

## Sections (read in order)

1. [Caveats for vacuum](<01_Caveats_for_vacuum.md>)
2. [Example syntax for vacuum](<02_Example_syntax_for_vacuum.md>)
3. [Full versus lite mode](<03_Full_versus_lite_mode.md>)
4. [Purge metadata-only deletes to force data rewrite](<04_Purge_metadata_only_deletes_to_for.md>)
5. [Cluster size recommendations for vacuum](<05_Cluster_size_recommendations_for_v.md>)
6. [Vacuum and low retention thresholds](<06_Vacuum_and_low_retention_threshold.md>)
7. [Audit information](<07_Audit_information.md>)
