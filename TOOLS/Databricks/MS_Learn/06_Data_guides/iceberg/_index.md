---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/iceberg"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Azure Databricks tables from Apache Iceberg clients

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure access to Azure Databricks tables from Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg](https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Apache Iceberg REST catalog lets supported clients, such as Apache Spark, Apache Flink, and Trino, read from and write to Unity Catalog-registered Iceberg tables on Azure Databricks.

To query views over Iceberg tables, see [External access to views](<../views_529de1.md>).

For a full list of supported integrations, see [Unity Catalog integrations](<../integrations.md>).

Note

Unity Catalog also has a read-only Iceberg REST Catalog API endpoint. This is a legacy endpoint. See [Read Databricks tables from Apache Iceberg clients (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/external-access-iceberg).

## Sections (read in order)

1. [Use the Unity Catalog Iceberg catalog endpoint](<01_Use_the_Unity_Catalog_Iceberg_cata.md>)
2. [Requirements](<02_Requirements.md>)
3. [Use Iceberg tables with Apache Spark](<03_Use_Iceberg_tables_with_Apache_Spa.md>)
4. [Access Azure Databricks tables with Snowflake](<04_Access_Azure_Databricks_tables_wit.md>)
5. [Use Azure Databricks tables with PyIceberg](<05_Use_Azure_Databricks_tables_with_P.md>)
6. [REST API curl example](<06_REST_API_curl_example.md>)
