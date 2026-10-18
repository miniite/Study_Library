---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/format_excel"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/format-excel"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Excel file format in Azure Data Factory and Azure Synapse Analytics

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/format-excel)

<!-- explainer:start -->
> **From Microsoft Learn** - This topic describes how to deal with Excel format in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/format-excel](https://learn.microsoft.com/en-us/azure/data-factory/format-excel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Follow this article when you want to **parse the Excel files**. The service supports both ".xls" and ".xlsx".

Excel format is supported for the following connectors: [Amazon S3](<../connector_amazon_simple_storage_service/_index.md>), [Amazon S3 Compatible Storage](<../connector_amazon_s3_compatible_storage/_index.md>), [Azure Blob](<../connector_azure_blob_storage/_index.md>), [Azure Data Lake Storage Gen1](<../connector_azure_data_lake_store/_index.md>), [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/_index.md>), [Azure Files](<../connector_azure_file_storage/_index.md>), [File System](<../connector_file_system/_index.md>), [FTP](<../connector_ftp/_index.md>), [Google Cloud Storage](<../connector_google_cloud_storage/_index.md>), [HDFS](<../connector_hdfs/_index.md>), [HTTP](<../connector_http/_index.md>), [Oracle Cloud Storage](<../connector_oracle_cloud_storage/_index.md>) and [SFTP](<../connector_sftp/_index.md>). It's supported as source but not sink. 

>**Note**
>".xls" format isn't supported while using [HTTP](<../connector_http/_index.md>).

## Sections (read in order)

1. [Dataset properties](<01_Dataset_properties.md>)
2. [Copy activity properties](<02_Copy_activity_properties.md>)
3. [Mapping data flow properties](<03_Mapping_data_flow_properties.md>)
4. [Handling very large Excel files](<04_Handling_very_large_Excel_files.md>)
