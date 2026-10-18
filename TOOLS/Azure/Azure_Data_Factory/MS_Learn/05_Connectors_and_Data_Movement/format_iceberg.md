---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/format_iceberg"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/format-iceberg"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Iceberg format in Azure Data Factory and Azure Synapse Analytics

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/format-iceberg)

<!-- explainer:start -->
> **From Microsoft Learn** - This topic describes how to deal with Iceberg format in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/format-iceberg](https://learn.microsoft.com/en-us/azure/data-factory/format-iceberg); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Follow this article when you want to **write the data into Iceberg format**. 

Iceberg format is supported for the following connectors: 

- [Azure Data Lake Storage Gen2](<connector_azure_data_lake_storage/_index.md>)

You can use Iceberg dataset in [Copy activity](<copy_activity_overview/_index.md>).

## Dataset properties

For a full list of sections and properties available for defining datasets, see the [Datasets](<../04_Core_Concepts/concepts_datasets_linked_services/_index.md>) article. This section provides a list of properties supported by the Iceberg format dataset.

| Property         | Description                                                  | Required |
| ---------------- | ------------------------------------------------------------ | -------- |
| type             | The type property of the dataset must be set to **Iceberg**. | Yes      |
| location         | Location settings of the file(s). Each file-based connector has its own location type and supported properties under `location`.  | Yes      |

Below is an example of Iceberg dataset on Azure Data Lake Storage Gen2:

```json
{
    "name": "IcebergDataset",
    "properties": {
        "type": "Iceberg",
        "linkedServiceName": {
            "referenceName": "<Azure Data Lake Storage Gen2 linked service name>",
            "type": "LinkedServiceReference"
        },
        "schema": [ < physical schema, optional, auto retrieved during authoring >
        ],
        "typeProperties": {
            "location": {
                "type": "AzureBlobFSLocation",
                "fileSystem": "filesystemname",
                "folderPath": "folder/subfolder",
            }
        }
    }
}

```

## Copy activity properties

For a full list of sections and properties available for defining activities, see the [Pipelines](<../04_Core_Concepts/concepts_pipelines_activities/_index.md>) article. This section provides a list of properties supported by the Iceberg sink.

### Iceberg as sink

The following properties are supported in the copy activity ***\*sink\**** section.

| Property       | Description                                                  | Required |
| -------------- | ------------------------------------------------------------ | -------- |
| type           | The type property of the copy activity source must be set to **IcebergSink**. | Yes      |
| formatSettings | A group of properties. Refer to **Iceberg write settings** table below. |    No      |
| storeSettings  | A group of properties on how to write data to a data store. Each file-based connector has its own supported write settings under `storeSettings`.  | No       |

Supported **Iceberg write settings** under `formatSettings`:

| Property      | Description                                                  | Required                                              |
| ------------- | ------------------------------------------------------------ | ----------------------------------------------------- |
| type          | The type of formatSettings must be set to **IcebergWriteSettings**. | Yes                                                   |

## Related connectors and formats

Here are some common connectors and formats related to the delimited text format:

- [Azure Data Lake Storage Gen2](<connector_azure_data_lake_storage/_index.md>)
- [Binary format](<format_binary/_index.md>)
- [Delta format](<format_delta.md>)
- [Excel format](<format_excel/_index.md>)
- [JSON format](<format_json/_index.md>)
- [Parquet format](<format_parquet/_index.md>)

## Related content

- [Data type mapping in dataset schemas](<copy_activity_schema_and_type_mapping/02_Data_type_mapping.md#data-type-mapping>)
- [Copy activity overview](<copy_activity_overview/_index.md>)
