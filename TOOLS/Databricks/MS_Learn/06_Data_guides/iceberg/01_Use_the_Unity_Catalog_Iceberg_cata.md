---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/iceberg/01_Use_the_Unity_Catalog_Iceberg_cata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Azure Databricks tables from Apache Iceberg clients - Use the Unity Catalog Iceberg catalog endpoint

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/6 of [Access Azure Databricks tables from Apache Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to configure access to Azure Databricks tables from Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg](https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog provides an implementation of the Iceberg REST catalog API specification.

Configure access using the endpoint `/api/2.1/unity-catalog/iceberg-rest`. See the [Iceberg REST API spec](https://github.com/apache/iceberg/blob/master/open-api/rest-catalog-open-api.yaml) for details on using this REST API.

Note

Azure Databricks has introduced credential vending for some Iceberg reader clients. Databricks recommends using credential vending to control access to cloud storage locations for supported systems. See [Unity Catalog credential vending for external system access](<../credential_vending.md>) and [Access Iceberg tables using external systems](<../../21_Tables/iceberg/_index.md>).

If credential vending is unsupported for your client, you must configure access from the client to the storage location containing the files and metadata for the Delta or Iceberg table. Refer to documentation for your Iceberg client for configuration details.
