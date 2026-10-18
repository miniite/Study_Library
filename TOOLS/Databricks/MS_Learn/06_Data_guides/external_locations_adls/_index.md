---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_locations_adls"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Unity Catalog to connect to an Azure Data Lake Storage Gen2 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location. After completing this connection, you can govern access to these ADLS Gen2 objects using Unity Catalog.

To connect to an ADLS Gen2 container path, you need two Unity Catalog securable objects. The first is a [storage credential](<../cloud_storage/_index.md>), which specifies an Azure managed identity that allows access to the ADLS Gen2 container. You need this storage credential for the second required object: an [external location](<../cloud_storage/_index.md>), which defines the path to your ADLS Gen2 storage location and the credentials required to access that location.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create a storage credential that accesses ADLS Gen2](<02_Create_a_storage_credential_that_a.md>)
3. [Create an external location for an ADLS Gen2 container](<03_Create_an_external_location_for_an.md>)
4. [Verify the connection](<04_Verify_the_connection.md>)
