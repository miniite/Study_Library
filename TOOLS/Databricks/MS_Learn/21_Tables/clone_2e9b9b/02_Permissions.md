---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone_2e9b9b/02_Permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clone a table on Azure Databricks - Permissions

[← Clone types](<01_Clone_types.md>) · [Examples →](<03_Examples.md>) · section 2/4 of [Clone a table on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Clone a Delta Lake or Apache Iceberg table on Azure Databricks to create an independent copy at a specific version. Deep clones copy both data and metadata. Shallow clones copy only metadata and reference source data files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must configure permissions for Azure Databricks table access control and your cloud provider.

### Table access control

The following permissions are required for both deep and shallow clones:

- `SELECT` permission on the source table.
- If you are using `CLONE` to create a new table, `CREATE` permission on the database in which you are creating the table.
- If you are using `CLONE` to replace a table, you must have `MODIFY` permission on the table.

### Cloud provider permissions

Readers of a deep clone need read access to the clone's directory. Writers need write access to the clone's directory.

Readers of a shallow clone need read access to both the source table's data files and the clone's directory, because data files remain in the source. Writers need write access to the clone's directory.
