---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/05_Table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Table

[← Schema](<04_Schema.md>) · [View →](<06_View.md>) · section 5/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [schema](#schema), a **table** is the primary securable object for structured data in Unity Catalog. Following are the types of tables in Azure Databricks:

- **Managed tables** are tables where the storage location path is determined by Unity Catalog. Importantly, the data itself still lives in your cloud account. Databricks recommends using managed tables to take advantage of the latest table features. See [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<../../21_Tables/managed/_index.md>).
- **External tables** are tables where you specify the storage location path. Unity Catalog continues to manage the table's metadata, but doesn't manage the data's lifecycle, optimization, storage location, or layout. See [Work with external tables](<../../21_Tables/external.md>).
- **Foreign tables** are tables from a foreign catalog that are registered in Unity Catalog. See [Work with foreign tables](<../../21_Tables/foreign.md>).

The following table summarizes important details about tables:

| Detail | Description |
| --- | --- |
| Usage privileges | To access a table, a user must have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema ([usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>)), in addition to the relevant table-level privilege such as `SELECT` or `MODIFY`. |
| Inheritance | Table privileges can be inherited from the parent schema or catalog. For example, granting `SELECT` on a schema automatically grants `SELECT` on all current and future tables in that schema. See [Privilege inheritance](<../permissions_concepts/_index.md>). |
| Read and write access | Use `SELECT` to grant read access and `MODIFY` to grant write access. Alternatively, grant finer-grained write access with the `INSERT`, `UPDATE`, and `DELETE` privileges ([Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types)). See [Fine-grained DML privileges](<../fine_grained_dml_privileges.md>). Foreign tables accessed through [Lakehouse Federation](<../../06_Data_guides/query_federation.md>) are read-only and do not support write access. |

For more information about tables, see [Azure Databricks tables](<../../21_Tables/tables.md>).
