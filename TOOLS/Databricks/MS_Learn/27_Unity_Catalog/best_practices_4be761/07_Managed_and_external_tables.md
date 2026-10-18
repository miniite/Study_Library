---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/07_Managed_and_external_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - Managed and external tables

[← Managed storage](<06_Managed_storage.md>) · [Managed and external volumes →](<08_Managed_and_external_volumes.md>) · section 7/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Managed tables* are fully managed by Unity Catalog, which means that Unity Catalog manages both the governance and the underlying data files for each managed table. They are always in Delta or Apache Iceberg format.

*External tables* are tables whose access from Azure Databricks is managed by Unity Catalog, but whose data lifecycle and file layout are managed using your cloud provider and other data platforms. When you create an external table in Azure Databricks, you specify its location, which must be on a path that is defined in a Unity Catalog *external location*.

Use managed tables:

- For most use cases. Databricks recommends managed tables and volumes because they allow you to take full advantage of Unity Catalog governance capabilities and performance optimizations, including:

  - Auto compaction
  - Auto optimize
  - Faster metadata reads (metadata caching)
  - Intelligent file size optimizations

  New Azure Databricks functionality gives precedence to managed tables.
- For all new tables.

Use external tables:

- When you're already using them and you are upgrading from Hive metastore to Unity Catalog.

  - Using external tables can provide a quick and seamless “one-click” upgrade without moving data.
  - Databricks recommends that you eventually migrate external tables to managed tables.
- If you have disaster recovery requirements for this data that cannot be met by managed tables.

  Managed tables cannot be registered across multiple metastores in the same cloud.
- If external readers or writers must be able to interact with the data from outside of Databricks.

  Typically, you should avoid letting external access even to the external tables that are registered in Unity Catalog. Doing so bypasses Unity Catalog access control, auditing, and lineage. It is a better practice to use managed tables and share data across regions or cloud providers using OpenSharing. If you must allow external access to external tables, limit it to reads, with all writes happening through Azure Databricks and Unity Catalog.

- You must support non-Delta or non-Iceberg tables, such as Parquet, Avro, ORC, and so forth.

More recommendations for using external tables:

- Databricks recommends that you create external tables using one external location per schema.
- Databricks strongly recommends against registering a table as an external table in more than one metastore due to the risk of consistency issues. For example, a change to the schema in one metastore will not register in the second metastore. Use OpenSharing for sharing data between metastores. See [Cross-region and cross-platform sharing](#x-region).

See also [Azure Databricks tables](<../../21_Tables/tables.md>).
