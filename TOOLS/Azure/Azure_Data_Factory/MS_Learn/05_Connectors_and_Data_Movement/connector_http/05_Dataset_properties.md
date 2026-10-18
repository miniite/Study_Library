---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_http/05_Dataset_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-http"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from an HTTP endpoint by using Azure Data Factory or Azure Synapse Analytics - Dataset properties

[← Linked service properties](<04_Linked_service_properties.md>) · [Copy Activity properties →](<06_Copy_Activity_properties.md>) · section 5/7 of [Copy data from an HTTP endpoint by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to copy data from a cloud or on-premises HTTP source to supported sink data stores by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-http](https://learn.microsoft.com/en-us/azure/data-factory/connector-http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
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

The following properties are supported for HTTP under `location` settings in format-based dataset:

| Property    | Description                                                  | Required |
| ----------- | ------------------------------------------------------------ | -------- |
| type        | The type property under `location` in dataset must be set to **HttpServerLocation**. | Yes      |
| relativeUrl | A relative URL to the resource that contains the data. The HTTP connector copies data from the combined URL: `[URL specified in linked service][relative URL specified in dataset]`.   | No       |

> **Note**
> The supported HTTP request payload size is around 500 KB. If the payload size you want to pass to your web endpoint is larger than 500 KB, consider batching the payload in smaller chunks.

**Example:**

```json
{
    "name": "DelimitedTextDataset",
    "properties": {
        "type": "DelimitedText",
        "linkedServiceName": {
            "referenceName": "<HTTP linked service name>",
            "type": "LinkedServiceReference"
        },
        "schema": [ < physical schema, optional, auto retrieved during authoring > ],
        "typeProperties": {
            "location": {
                "type": "HttpServerLocation",
                "relativeUrl": "<relative url>"
            },
            "columnDelimiter": ",",
            "quoteChar": "\"",
            "firstRowAsHeader": true,
            "compressionCodec": "gzip"
        }
    }
}
```
