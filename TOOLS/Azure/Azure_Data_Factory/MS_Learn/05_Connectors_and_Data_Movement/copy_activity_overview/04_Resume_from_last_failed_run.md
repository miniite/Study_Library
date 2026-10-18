---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_overview/04_Resume_from_last_failed_run"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy activity in Azure Data Factory and Azure Synapse Analytics - Resume from last failed run

[← Configuration](<03_Configuration.md>) · [Add additional columns during copy →](<05_Add_additional_columns_during_copy.md>) · section 4/6 of [Copy activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about the Copy activity in Azure Data Factory and Azure Synapse Analytics. You can use it to copy data from a supported source data store to a supported sink data store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-overview](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Copy activity supports resume from last failed run when you copy large size of files as-is with binary format between file-based stores and choose to preserve the folder/file hierarchy from source to sink, for example, to migrate data from Amazon S3 to Azure Data Lake Storage Gen2. It applies to the following file-based connectors: [Amazon S3](<../connector_amazon_simple_storage_service/_index.md>), [Amazon S3 Compatible Storage](<../connector_amazon_s3_compatible_storage/_index.md>) [Azure Blob](<../connector_azure_blob_storage/_index.md>), [Azure Data Lake Storage Gen1](<../connector_azure_data_lake_store/_index.md>), [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/_index.md>), [Azure Files](<../connector_azure_file_storage/_index.md>), [File System](<../connector_file_system/_index.md>), [FTP](<../connector_ftp/_index.md>), [Google Cloud Storage](<../connector_google_cloud_storage/_index.md>), [HDFS](<../connector_hdfs/_index.md>), [Oracle Cloud Storage](<../connector_oracle_cloud_storage/_index.md>), and [SFTP](<../connector_sftp/_index.md>).

You can use the copy activity resume in the following two ways:

- **Activity level retry:** You can set retry count on copy activity. During the pipeline execution, if this copy activity run fails, the next automatic retry starts from last trial's failure point.
- **Rerun from failed activity:** After pipeline execution completion, you can also trigger a rerun from the failed activity in the ADF UI monitoring view or programmatically. If the failed activity is a copy activity, the pipeline won't only rerun from this activity, but also resume from the previous run's failure point.

    ![Copy resume](<../../_media/resume_copy_ddc2db.png>)

Few points to note:

- Resume happens at file level. If copy activity fails when copying a file, in next run, this specific file will be recopied.
- For resume to work properly, don't change the copy activity settings between the reruns.
- When you copy data from Amazon S3, Azure Blob, Azure Data Lake Storage Gen2, and Google Cloud Storage, copy activity can resume from arbitrary number of copied files. While for the rest of file-based connectors as source, currently copy activity supports resume from a limited number of files, usually at the range of tens of thousands and varies depending on the length of the file paths; files beyond this number will be recopied during reruns.

For other scenarios than binary file copy, copy activity rerun starts from the beginning.

>[!Note]
>Resuming from last failed run via self-hosted integration runtime is now only supported in the self-hosted integration runtime version 5.43.8935.2 or above.

## Preserve metadata along with data

While copying data from source to sink, in scenarios like data lake migration, you can also choose to preserve the metadata and ACLs along with data using copy activity. See [Preserve metadata](<../copy_activity_preserve_metadata.md>) for details.

## Add metadata tags to file based sink

When the sink is Azure Storage based (Azure data lake storage or Azure Blob Storage), we can opt to add some metadata to the files. These metadata will be appearing as part of the file properties as Key-Value pairs. 
For all the types of file based sinks, you can add metadata involving dynamic content using the pipeline parameters, system variables, functions, and variables. 
In addition to this, for binary file based sink, you have the option to add Last Modified datetime (of the source file) using the keyword $$LASTMODIFIED, and custom values as a metadata to the sink file.

## Schema and data type mapping

See [Schema and data type mapping](<../copy_activity_schema_and_type_mapping/_index.md>) for information about how the Copy activity maps your source data to your sink.
