---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_amazon_simple_storage_service/04_Dataset_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-simple-storage-service"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Amazon Simple Storage Service using Azure Data Factory or Azure Synapse Analytics - Dataset properties

[← Linked service properties](<03_Linked_service_properties.md>) · [Copy activity properties →](<05_Copy_activity_properties.md>) · section 4/8 of [Copy and transform data in Amazon Simple Storage Service using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to copy data from Amazon Simple Storage Service (S3), and transform data in Amazon Simple Storage Service (S3) using Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-simple-storage-service](https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-simple-storage-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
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

The following properties are supported for Amazon S3 under `location` settings in a format-based dataset:

| Property   | Description                                                  | Required |
| ---------- | ------------------------------------------------------------ | -------- |
| type       | The **type** property under `location` in a dataset must be set to **AmazonS3Location**. | Yes      |
| bucketName | The S3 bucket name.                                          | Yes      |
| folderPath | The path to the folder under the given bucket. If you want to use a wildcard to filter the folder, skip this setting and specify that in the activity source settings. | No       |
| fileName   | The file name under the given bucket and folder path. If you want to use a wildcard to filter files, skip this setting and specify that in the activity source settings. | No       |
| version | The version of the S3 object, if S3 versioning is enabled. If it's not specified, the latest version will be fetched. |No |

**Example:**

```json
{
    "name": "DelimitedTextDataset",
    "properties": {
        "type": "DelimitedText",
        "linkedServiceName": {
            "referenceName": "<Amazon S3 linked service name>",
            "type": "LinkedServiceReference"
        },
        "schema": [ < physical schema, optional, auto retrieved during authoring > ],
        "typeProperties": {
            "location": {
                "type": "AmazonS3Location",
                "bucketName": "bucketname",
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
