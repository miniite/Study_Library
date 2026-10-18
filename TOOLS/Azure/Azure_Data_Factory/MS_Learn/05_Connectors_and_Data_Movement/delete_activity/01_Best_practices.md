---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/delete_activity/01_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/delete-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delete Activity in Azure Data Factory and Azure Synapse Analytics - Best practices

[← overview](<_index.md>) · [Create a Delete activity with UI →](<02_Create_a_Delete_activity_with_UI.md>) · section 1/9 of [Delete Activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn how to delete files in various file stores with the Delete Activity in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/delete-activity](https://learn.microsoft.com/en-us/azure/data-factory/delete-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here are some recommendations for using the Delete activity:

-   Back up your files before deleting them with the Delete activity in case you need to restore them in the future.

-   Make sure that the service has write permissions to delete folders or files from the storage store.

-   Make sure you aren't deleting files that are being written at the same time. 

-   If you want to delete files or folder from an on-premises system, make sure you're using a self-hosted integration runtime with a version greater than 3.14.

## Supported data stores

- [Azure Blob storage](<../connector_azure_blob_storage/_index.md>)
- [Azure Data Lake Storage Gen1](<../connector_azure_data_lake_store/_index.md>)
- [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/_index.md>)
- [Azure Files](<../connector_azure_file_storage/_index.md>)
- [File System](<../connector_file_system/_index.md>)
- [FTP](<../connector_ftp/_index.md>)
- [SFTP](<../connector_sftp/_index.md>)
- [Microsoft Fabric Lakehouse](<../connector_microsoft_fabric_lakehouse/_index.md>)
- [Amazon S3](<../connector_amazon_simple_storage_service/_index.md>)
- [Amazon S3 Compatible Storage](<../connector_amazon_s3_compatible_storage/_index.md>)
- [Google Cloud Storage](<../connector_google_cloud_storage/_index.md>)
- [Oracle Cloud Storage](<../connector_oracle_cloud_storage/_index.md>)
- [HDFS](<../connector_hdfs/_index.md>)
