---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone_2e9b9b/04_Clone_operation_behavior_for_legac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clone a table on Azure Databricks - Clone operation behavior for legacy Hive metastore

[← Examples](<03_Examples.md>) · [overview ↑](<_index.md>) · section 4/4 of [Clone a table on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Clone a Delta Lake or Apache Iceberg table on Azure Databricks to create an independent copy at a specific version. Deep clones copy both data and metadata. Shallow clones copy only metadata and reference source data files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

In Databricks Runtime 13.3 LTS and above, Unity Catalog managed tables support shallow clones. Clone behavior for Unity Catalog tables differs from clone behavior in other environments. See [Shallow clone for Unity Catalog tables](<../clone_unity_catalog/_index.md>).

For a Delta Lake table registered to the Hive metastore or a collection of files not registered as a table, clone has the following behaviors:

- Changes to deep or shallow clones don't affect the source table.
- Shallow clones reference data files in the source directory. If you run `VACUUM` on the source table, clients can no longer read those data files and this raises a `FileNotFoundException`. To repair, run clone with `replace` on the shallow clone. If this happens often, consider using a deep clone, which doesn't depend on the source table.
- Deep clones don't depend on the source table but are expensive to create because they copy both the data and the metadata.
- Cloning with `replace` to a target that already has a table at that path creates a Delta log if one doesn't exist. Run `VACUUM` to clean up any existing data.
- For existing Delta Lake tables, cloning creates a new incremental commit that includes only new metadata and data from the source table since the last clone.
- Cloning a table differs from `Create Table As Select` (`CTAS`). A clone copies the source table metadata in addition to the data. You don't need to specify partitioning, format, invariants, nullability, or other settings.
- A cloned table has an independent history from its source table. Time travel queries on a cloned table don't work with the same inputs as on the source table.
