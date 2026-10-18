---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/09_Dataset_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Data Lake Storage Gen2 using Azure Data Factory or Azure Synapse Analytics - Dataset properties

[← Linked service properties - User-assigned managed identity authentication](<08_Linked_service_properties_User_ass.md>) · [Copy activity properties →](<10_Copy_activity_properties.md>) · section 9/19 of [Copy and transform data in Azure Data Lake Storage Gen2 using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/19)** - Learn how to copy data to and from Azure Data Lake Storage Gen2, and transform data in Azure Data Lake Storage Gen2 using Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a full list of sections and properties available for defining datasets, see [Datasets](<../../04_Core_Concepts/concepts_datasets_linked_services/_index.md>).

Azure Data Factory supports the following file formats. Refer to each article for format-based settings.

- [Avro format](<../format_avro/_index.md>)
- [Binary format](<../format_binary/_index.md>)
- [Delimited text format](<../format_delimited_text/_index.md>)
- [Excel format](<../format_excel/_index.md>)
- [Iceberg format](<../format_iceberg.md>)
- [JSON format](<../format_json/_index.md>)
- [ORC format](<../format_orc/_index.md>)
- [Parquet format](<../format_parquet/_index.md>)
- [XML format](<../format_xml/_index.md>)

The following properties are supported for Data Lake Storage Gen2 under `location` settings in the format-based dataset:

| Property   | Description                                                  | Required |
| ---------- | ------------------------------------------------------------ | -------- |
| type       | The type property under `location` in the dataset must be set to **AzureBlobFSLocation**. | Yes      |
| fileSystem | The Data Lake Storage Gen2 file system name.                              | No       |
| folderPath | The path to a folder under the given file system. If you want to use a wildcard to filter folders, skip this setting and specify it in activity source settings. | No       |
| fileName   | The file name under the given fileSystem + folderPath. If you want to use a wildcard to filter files, skip this setting and specify it in activity source settings. | No       |

**Example:**

```json
{
    "name": "DelimitedTextDataset",
    "properties": {
        "type": "DelimitedText",
        "linkedServiceName": {
            "referenceName": "<Data Lake Storage Gen2 linked service name>",
            "type": "LinkedServiceReference"
        },
        "schema": [ < physical schema, optional, auto retrieved during authoring > ],
        "typeProperties": {
            "location": {
                "type": "AzureBlobFSLocation",
                "fileSystem": "filesystemname",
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
