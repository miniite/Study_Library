---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_blob_storage/10_Dataset_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Blob Storage by using Azure Data Factory or Azure Synapse Analytics - Dataset properties

[← Linked service properties - User-assigned managed identity authentication](<09_Linked_service_properties_User_ass.md>) · [Copy activity properties →](<11_Copy_activity_properties.md>) · section 10/20 of [Copy and transform data in Azure Blob Storage by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/20)** - Learn how to copy data to and from Blob storage, and transform data in Blob storage using Azure Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a full list of sections and properties available for defining datasets, see the [Datasets](<../../04_Core_Concepts/concepts_datasets_linked_services/_index.md>) article. 

Azure Data Factory supports the following file formats. Refer to each article for format-based settings.

- [Avro format](<../format_avro/_index.md>)
- [Binary format](<../format_binary/_index.md>)
- [Delimited text format](<../format_delimited_text/_index.md>)
- [Excel format](<../format_excel/_index.md>)
- [JSON format](<../format_json/_index.md>)
- [ORC format](<../format_orc/_index.md>)
- [Parquet format](<../format_parquet/_index.md>)
- [XML format](<../format_xml/_index.md>) 

The following properties are supported for Azure Blob Storage under `location` settings in a format-based dataset:

| Property   | Description                                                  | Required |
| ---------- | ------------------------------------------------------------ | -------- |
| type       | The **type** property of the location in the dataset must be set to **AzureBlobStorageLocation**. | Yes      |
| container  | The blob container.                                          | Yes      |
| folderPath | The path to the folder under the given container. If you want to use a wildcard to filter the folder, skip this setting and specify that in activity source settings. | No       |
| fileName   | The file name under the given container and folder path. If you want to use wildcard to filter files, skip this setting and specify that in activity source settings. | No       |

**Example:**

```json
{
    "name": "DelimitedTextDataset",
    "properties": {
        "type": "DelimitedText",
        "linkedServiceName": {
            "referenceName": "<Azure Blob Storage linked service name>",
            "type": "LinkedServiceReference"
        },
        "schema": [ < physical schema, optional, auto retrieved during authoring > ],
        "typeProperties": {
            "location": {
                "type": "AzureBlobStorageLocation",
                "container": "containername",
                "folderPath": "folder/subfolder"
            },
            "columnDelimiter": ",",
            "quoteChar": "\"",
            "firstRowAsHeader": true,
            "compressionCodec": "gzip"
        }
    }
}
```
