---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/supported_file_formats_and_compression_codecs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/supported-file-formats-and-compression-codecs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported file formats and compression codecs by copy activity in Azure Data Factory and Azure Synapse pipelines

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/supported-file-formats-and-compression-codecs)

<!-- explainer:start -->
> **From Microsoft Learn** - This topic describes the file formats and compression codes that are supported by copy activity in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/supported-file-formats-and-compression-codecs](https://learn.microsoft.com/en-us/azure/data-factory/supported-file-formats-and-compression-codecs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

*This article applies to the following connectors: [Amazon S3](<connector_amazon_simple_storage_service/_index.md>), [Amazon S3 Compatible Storage](<connector_amazon_s3_compatible_storage/_index.md>), [Azure Blob](<connector_azure_blob_storage/_index.md>), [Azure Data Lake Storage Gen1](<connector_azure_data_lake_store/_index.md>), [Azure Data Lake Storage Gen2](<connector_azure_data_lake_storage/_index.md>), [Azure Files](<connector_azure_file_storage/_index.md>), [File System](<connector_file_system/_index.md>), [FTP](<connector_ftp/_index.md>), [Google Cloud Storage](<connector_google_cloud_storage/_index.md>), [HDFS](<connector_hdfs/_index.md>), [HTTP](<connector_http/_index.md>), [Oracle Cloud Storage](<connector_oracle_cloud_storage/_index.md>) and [SFTP](<connector_sftp/_index.md>).*

Azure Data Factory supports the following file formats. Refer to each article for format-based settings.

- [Avro format](<format_avro/_index.md>)
- [Binary format](<format_binary/_index.md>)
- [Delimited text format](<format_delimited_text/_index.md>)
- [Excel format](<format_excel/_index.md>)
- [JSON format](<format_json/_index.md>)
- [ORC format](<format_orc/_index.md>)
- [Parquet format](<format_parquet/_index.md>)
- [XML format](<format_xml/_index.md>) 

You can use the [Copy activity](<copy_activity_overview/_index.md>) to copy files as-is between two file-based data stores, in which case the data is copied efficiently without any serialization or deserialization. 

In addition, you can also parse or generate files of a given format. For example, you can perform the following:

* Copy data from a SQL Server database and write to Azure Data Lake Storage Gen2 in Parquet format.
* Copy files in text (CSV) format from an on-premises file system and write to Azure Blob storage in Avro format.
* Copy zipped files from an on-premises file system, decompress them on-the-fly, and write extracted files to Azure Data Lake Storage Gen2.
* Copy data in Gzip compressed-text (CSV) format from Azure Blob storage and write it to Azure SQL Database.
* Many more activities that require serialization/deserialization or compression/decompression.

## Related content

See the other Copy Activity articles:

- [Copy activity overview](<copy_activity_overview/_index.md>)
- [Copy activity performance](<copy_activity_performance/_index.md>)
