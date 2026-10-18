---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/s3_external_location_manual"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an AWS S3 external location (read-only)

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Catalog Explorer or SQL to connect to an AWS S3 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/s3/s3-external-location-manual); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to connect to an AWS S3 bucket by first creating a [storage credential](<../cloud_storage/_index.md>) object, then creating an [external location](<../cloud_storage/_index.md>) object using Catalog Explorer or SQL. You must create the storage credential before creating the external location. For more information about storage credentials and external locations, see [How does Unity Catalog govern access to cloud storage?](<../cloud_storage/_index.md>).

Support for S3 in Azure Databricks is read-only.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create a storage credential that accesses an AWS S3 bucket](<02_Create_a_storage_credential_that_a.md>)
3. [Create an external location for an AWS S3 bucket](<03_Create_an_external_location_for_an.md>)
