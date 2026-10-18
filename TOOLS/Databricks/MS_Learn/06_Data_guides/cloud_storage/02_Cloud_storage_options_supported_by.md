---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/cloud_storage/02_Cloud_storage_options_supported_by"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to cloud object storage using Unity Catalog - Cloud storage options supported by Unity Catalog

[← How does Unity Catalog use cloud storage?](<01_How_does_Unity_Catalog_use_cloud_s.md>) · [How does Unity Catalog govern access to cloud storage? →](<03_How_does_Unity_Catalog_govern_acce.md>) · section 2/4 of [Connect to cloud object storage using Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how Unity Catalog uses cloud object storage and how to access cloud storage from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog supports the following cloud storage options for Azure Databricks.

| Cloud storage option | Description |
| --- | --- |
| Azure Data Lake Storage containers | Azure Data Lake Storage is appropriate for most Azure Databricks use cases. See [Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location](<../external_locations_adls/_index.md>). |
| AWS S3 buckets | Azure Databricks supports cross-platform read-only access to S3 buckets. See [Connect to an AWS S3 external location (read-only)](<../s3_external_location_manual/_index.md>). |
| Cloudflare R2 buckets | Cloudflare R2 is intended primarily for OpenSharing use cases in which you want to avoid data egress fees. See [Connect to a Cloudflare R2 external location](<../external_locations_r2/_index.md>). |
| DBFS Root | [DBFS root](<../dbfs_root.md>) is a legacy cloud storage location. Although Databricks recommends against storing data in DBFS root storage, your workspace might do so because of legacy practices. See [Connect to a DBFS root external location (legacy)](<../external_locations_dbfs_root.md>). |
