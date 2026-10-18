---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg/02_Access_Iceberg_tables_using_extern"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/iceberg/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Apache Iceberg in Azure Databricks? - Access Iceberg tables using external systems

[← Requirements + Create Iceberg tables in Unity Catalog](<01_Requirements_Create_Iceberg_tables.md>) · [Create a materialized view compatible with external Iceberg readers →](<03_Create_a_materialized_view_compati.md>) · section 2/5 of [What is Apache Iceberg in Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Apache Iceberg on Azure Databricks supports managed and foreign Iceberg tables in Unity Catalog with ACID transactions, schema evolution, and time travel.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/iceberg/](https://learn.microsoft.com/en-us/azure/databricks/iceberg/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can access all Iceberg tables in Unity Catalog using the [Iceberg REST Catalog API](https://github.com/apache/iceberg/blob/main/open-api/rest-catalog-open-api.yaml). This open API supports read and write operations from external Iceberg engines across different languages and platforms. See [Access Azure Databricks tables from Apache Iceberg clients](<../../06_Data_guides/iceberg/_index.md>).

Note

External Iceberg engines can't read [views](<../../06_Data_guides/views.md>) defined in Unity Catalog. See [Limitations](#limits).

The REST Catalog supports credential vending, which delivers temporary credentials to external engines for accessing the underlying storage. For more information, see [Unity Catalog credential vending for external system access](<../../06_Data_guides/credential_vending.md>).

Warning

Credential vending is not supported on workspaces that use default storage. See [Limitations](<../../25_Administration/default_storage.md#limitations>).

## Clone managed tables using Iceberg

You can create a full, independent copy of a managed table that uses Iceberg with `DEEP CLONE`. A deep clone copies the table's data files and metadata to a new managed table using Iceberg in Unity Catalog. See [Clone a managed table that uses Iceberg](<../clone.md>).
