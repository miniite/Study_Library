---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/02_Supported_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-get-metadata-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get Metadata activity in Azure Data Factory or Azure Synapse Analytics - Supported capabilities

[← Create a Get Metadata activity with UI](<01_Create_a_Get_Metadata_activity_wit.md>) · [Syntax →](<03_Syntax.md>) · section 2/4 of [Get Metadata activity in Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use the Get Metadata activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-get-metadata-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-get-metadata-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Get Metadata activity takes a dataset as an input and returns metadata information as output. Currently, the following connectors and the corresponding retrievable metadata are supported. The maximum size of returned metadata is **4 MB**.

### Supported connectors

**File storage**

| Connector/Metadata | itemName<br>(file/folder) | itemType<br>(file/folder) | size<br>(file) | created<br>(file/folder) | lastModified<sup>1</sup><br>(file/folder) |childItems<br>(folder) |contentMD5<br>(file) | structure<sup>2</sup><br/>(file) | columnCount<sup>2</sup><br>(file) | exists<sup>3</sup><br>(file/folder) |
|:--- |:--- |:--- |:--- |:--- |:--- |:--- |:--- |:--- |:--- |:--- |
| [Amazon S3](<../../05_Connectors_and_Data_Movement/connector_amazon_simple_storage_service/_index.md>) | √/√ | √/√ | √ | x/x | √/√ | √ | x | √ | √ | √/√ |
| [Amazon S3 Compatible Storage](<../../05_Connectors_and_Data_Movement/connector_amazon_s3_compatible_storage/_index.md>) | √/√ | √/√ | √ | x/x | √/√ | √ | x | √ | √ | √/√ |
| [Google Cloud Storage](<../../05_Connectors_and_Data_Movement/connector_google_cloud_storage/_index.md>) | √/√ | √/√ | √ | x/x | √/√ | √ | x | √ | √ | √/√ |
| [Oracle Cloud Storage](<../../05_Connectors_and_Data_Movement/connector_oracle_cloud_storage/_index.md>) | √/√ | √/√ | √ | x/x | √/√ | √ | x | √ | √ | √/√ |
| [Azure Blob storage](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>) | √/√ | √/√ | √ | x/x | √/√ | √ | √ | √ | √ | √/√ |
| [Azure Data Lake Storage Gen1](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_store/_index.md>) | √/√ | √/√ | √ | x/x | √/√ | √ | x | √ | √ | √/√ |
| [Azure Data Lake Storage Gen2](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>) | √/√ | √/√ | √ | x/x | √/√ | √ | √ | √ | √ | √/√ |
| [Azure Files](<../../05_Connectors_and_Data_Movement/connector_azure_file_storage/_index.md>) | √/√ | √/√ | √ | √/√ | √/√ | √ | x | √ | √ | √/√ |
| [Microsoft Fabric Lakehouse](<../../05_Connectors_and_Data_Movement/connector_microsoft_fabric_lakehouse/_index.md>) | √/√ | √/√ | √ | x/x | √/√ | √ | √ | √ | √ | √/√ |
| [File system](<../../05_Connectors_and_Data_Movement/connector_file_system/_index.md>) | √/√ | √/√ | √ | √/√ | √/√ | √ | x | √ | √ | √/√ |
| [SFTP](<../../05_Connectors_and_Data_Movement/connector_sftp/_index.md>) | √/√ | √/√ | √ | x/x | √/√ | √ | x | √ | √ | √/√ |
| [FTP](<../../05_Connectors_and_Data_Movement/connector_ftp/_index.md>) | √/√ | √/√ | √ | x/x	| x/x | √ | x | √ | √ | √/√ |

<sup>1</sup> Metadata `lastModified`:
- For Amazon S3, Amazon S3 Compatible Storage, Google Cloud Storage, and Oracle Cloud Storage, `lastModified` applies to the bucket and the key but not to the virtual folder, and `exists` applies to the bucket and the key but not to the prefix or virtual folder. 
- For Azure Blob storage, `lastModified` applies to the container and the blob but not to the virtual folder.

<sup>2</sup> Metadata `structure` and `columnCount` aren't supported when getting metadata from Binary, JSON, or XML files.

<sup>3</sup> Metadata `exists`: For Amazon S3, Amazon S3 Compatible Storage, Google Cloud Storage, and Oracle Cloud Storage, `exists` applies to the bucket and the key but not to the prefix or virtual folder.

Note the following points:

- When using Get Metadata activity against a folder, make sure you have LIST/EXECUTE permission to the given folder.
- Wildcard filter on folders/files isn't supported for Get Metadata activity.
- `modifiedDatetimeStart` and `modifiedDatetimeEnd` filter set on connector:

    - These two properties are used to filter the child items when getting metadata from a folder. It doesn't apply when getting metadata from a file.
    - When such filter is used, the `childItems` in output includes only the files that are modified within the specified range but not folders.
    - To apply such filter, GetMetadata activity enumerates all the files in the specified folder and check the modified time. Avoid pointing to a folder with a large number of files even if the expected qualified file count is small. 

**Relational database**

| Connector/Metadata | structure | columnCount | exists |
|:--- |:--- |:--- |:--- |
| [Amazon RDS for SQL Server](<../../05_Connectors_and_Data_Movement/connector_amazon_rds_for_sql_server/_index.md>) | √ | √ | √ |
| [Azure SQL Database](<../../05_Connectors_and_Data_Movement/connector_azure_sql_database/_index.md>) | √ | √ | √ |
| [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview) | √ | √ | √ |
| [Azure Synapse Analytics](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/_index.md>) | √ | √ | √ |
| [SQL Server](<../../05_Connectors_and_Data_Movement/connector_sql_server/_index.md>) | √ | √ | √ |

### Metadata options

You can specify the following metadata types in the Get Metadata activity field list to retrieve the corresponding information:

| Metadata type | Description |
|:--- |:--- |
| itemName | Name of the file or folder. |
| itemType | Type of the file or folder. Returned value is `File` or `Folder`. |
| size | Size of the file, in bytes. Applicable only to files. |
| created | Created datetime of the file or folder. |
| lastModified | Last modified datetime of the file or folder. |
| childItems | List of subfolders and files in the given folder. Applicable only to folders. Returned value is a list of the name and type of each child item. |
| contentMD5 | MD5 of the file. Applicable only to files. |
| structure | Data structure of the file or relational database table. Returned value is a list of column names and column types. |
| columnCount | Number of columns in the file or relational table. |
| exists| Whether a file, folder, or table exists. If `exists` is specified in the Get Metadata field list, the activity doesn't fail even if the file, folder, or table doesn't exist. Instead, `exists: false` is returned in the output. |

> **Tip**
> When you want to validate that a file, folder, or table exists, specify `exists` in the Get Metadata activity field list. You can then check the `exists: true/false` result in the activity output. If `exists` isn't specified in the field list, the Get Metadata activity fails if the object isn't found.

> **Note**
> When you get metadata from file stores and configure `modifiedDatetimeStart` or `modifiedDatetimeEnd`, the `childItems` in the output include only files in the specified path that have a last modified time within the specified range. Items in subfolders aren't included.

> **Note**
> For the **Structure** field list to provide the actual data structure for delimited text and Excel format datasets, you must enable the `First Row as Header` property, which is supported only for these data sources.
