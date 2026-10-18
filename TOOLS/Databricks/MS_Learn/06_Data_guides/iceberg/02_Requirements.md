---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/iceberg/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Azure Databricks tables from Apache Iceberg clients - Requirements

[← Use the Unity Catalog Iceberg catalog endpoint](<01_Use_the_Unity_Catalog_Iceberg_cata.md>) · [Use Iceberg tables with Apache Spark →](<03_Use_Iceberg_tables_with_Apache_Spa.md>) · section 2/6 of [Access Azure Databricks tables from Apache Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to configure access to Azure Databricks tables from Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg](https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports Iceberg REST catalog access to tables as part of Unity Catalog. You must have Unity Catalog enabled in your workspace to use these endpoints. The following table types are accessible using the Iceberg REST Catalog:

| Topic | Read | Write |
| --- | --- | --- |
| Managed Iceberg | Yes | Yes |
| Foreign Iceberg | Yes | No |
| Managed Delta (with Iceberg reads enabled) | Yes | No |
| External Delta (with Iceberg reads enabled) | Yes | No |

Foreign Iceberg tables are not automatically refreshed when using the Iceberg REST Catalog API to read tables. To refresh, you must run `REFRESH FOREIGN TABLE` to read the latest snapshot. Credential vending on Foreign Iceberg tables is not supported.

Note

You must configure Delta tables to be accessible using the Iceberg REST Catalog API. See [Read Delta Lake tables with Iceberg clients](<../../21_Tables/iceberg_reads/_index.md>).

You must complete the following configuration steps to configure access to read from or write to Azure Databricks tables from Iceberg clients using the Iceberg REST catalog:

- Enable *External data access* for your metastore. See [Enable external data access on the metastore](<../admin.md#external-data-access>).
- Grant the principal configuring the integration the `EXTERNAL USE SCHEMA` privilege on the schema containing the tables. See [Grant a principal Unity Catalog privileges](<../admin.md#external-schema>).
- Authenticate using a Azure Databricks personal access token or OAuth. See [Authorize access to Azure Databricks resources](<../../23_Developers/auth.md>).

Note

The Iceberg specification does not allow duplicate data files in a single table snapshot. To prevent this, when detected, Unity Catalog blocks external engines from committing duplicate data files to the table.

Note

To read tables with [row filters or column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>) attached from an external Iceberg client, see [Cross-engine attribute-based access controls (ABAC)](<../cross_engine_abac.md>) for required client versions and configuration.
