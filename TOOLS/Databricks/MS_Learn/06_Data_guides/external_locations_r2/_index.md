---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_locations_r2"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a Cloudflare R2 external location

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Unity Catalog to connect to a Cloudflare R2 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-r2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to connect to a Cloudflare R2 external location. After you connect, you can govern access to these R2 objects using Unity Catalog.

To successfully connect to a Cloudflare R2 path, you need two Unity Catalog securable objects. The first is a [storage credential](<../cloud_storage/_index.md>), which specifies an R2 API token that allows access to the R2 location. You need this storage credential for the second required object: an [external location](<../cloud_storage/_index.md>), which defines the path to your R2 storage location and the credentials required to access that location.

## Sections (read in order)

1. [Requirements + Step 1: Configure an R2 bucket](<01_Requirements_Step_1_Configure_an_R.md>)
2. [Step 2: Create the storage credential](<02_Step_2_Create_the_storage_credenti.md>)
3. [Step 3: Create the external location](<03_Step_3_Create_the_external_locatio.md>)
