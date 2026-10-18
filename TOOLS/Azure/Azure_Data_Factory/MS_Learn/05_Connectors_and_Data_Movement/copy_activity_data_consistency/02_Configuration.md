---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_data_consistency/02_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-data-consistency"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data consistency verification in copy activity - Configuration

[← Supported data stores and scenarios](<01_Supported_data_stores_and_scenario.md>) · [Monitoring →](<03_Monitoring.md>) · section 2/3 of [Data consistency verification in copy activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about how to enable data consistency verification in a copy activity in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-data-consistency](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-data-consistency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example provides a JSON definition to enable data consistency verification in Copy Activity: 

```json
{
  "name":"CopyActivityDataConsistency",
  "type":"Copy",
  "typeProperties": { 
    "source": { 
        "type": "BinarySource", 
        "storeSettings": { 
            "type": "AzureDataLakeStoreReadSettings", 
            "recursive": true 
        } 
    }, 
    "sink": { 
        "type": "BinarySink", 
        "storeSettings": { 
            "type": "AzureDataLakeStoreWriteSettings" 
        } 
    }, 
    "validateDataConsistency": true, 
    "skipErrorFile": { 
        "dataInconsistency": true 
    }, 
    "logSettings": {
        "enableCopyActivityLog": true,
        "copyActivityLogSettings": {
            "logLevel": "Warning",
            "enableReliableLogging": false
        },
        "logLocationSettings": {
            "linkedServiceName": {
               "referenceName": "ADLSGen2",
               "type": "LinkedServiceReference"
            },
            "path": "sessionlog/"
        }
    }
} 
```

Property | Description | Allowed values | Required
-------- | ----------- | -------------- | -------- 
validateDataConsistency | If you set true for this property, when copying binary files, copy activity will check file size, lastModifiedDate, and checksum for each binary file copied from source to destination store to ensure the data consistency between source and destination store. When copying tabular data, copy activity will check the total row count after job completes, ensuring the total number of rows read from the source is same as the number of rows copied to the destination plus the number of incompatible rows that were skipped. Be aware the copy performance is affected by enabling this option.  | True<br/>False (default) | No
dataInconsistency | One of the key-value pairs within skipErrorFile property bag to determine if you want to skip the inconsistent files. <br/> -True: you want to copy the rest by skipping inconsistent files.<br/> - False: you want to abort the copy activity once inconsistent file found.<br/>Be aware this property is only valid when you are copying binary files and set validateDataConsistency as True.  | True<br/>False (default) | No
logSettings | A group of properties that can be specified to enable session log to log skipped files. | | No
linkedServiceName | The linked service of [Azure Blob Storage](<../connector_azure_blob_storage/03_Linked_service_properties.md#linked-service-properties>) or [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/03_Linked_service_properties.md#linked-service-properties>) to store the session log files. | The names of an `AzureBlobStorage` or `AzureBlobFS` types linked service, which refers to the instance that you use to store the log files. | No
path | The path of the log files. | Specify the path that you want to store the log files. If you do not provide a path, the service creates a container for you. | No

>**Note**
>- When copying binary files from or to Azure Blob or Azure Data Lake Storage Gen2, the service does block level checksum verification leveraging [Azure Blob API](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.storage.blob.blobrequestoptions?view=azure-dotnet-legacy&preserve-view=true) and [Azure Data Lake Storage Gen2 API](https://learn.microsoft.com/en-us/rest/api/storageservices/datalakestoragegen2/path/update#request-headers). If ContentMD5 on files exist on Azure Blob or Azure Data Lake Storage Gen2 as data sources, the service does file level checksum verification after reading the files as well. After copying files to Azure Blob or Azure Data Lake Storage Gen2 as data destination, the service writes ContentMD5 to Azure Blob or Azure Data Lake Storage Gen2 which can be further consumed by downstream applications for data consistency verification.
>- The service does file size verification when copying binary files between any storage stores.
