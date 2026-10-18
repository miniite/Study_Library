---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/format_orc/03_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/format-orc"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ORC format in Azure Data Factory and Synapse Analytics - Mapping data flow properties

[← Copy activity properties](<02_Copy_activity_properties.md>) · [Using Self-hosted Integration Runtime →](<04_Using_Self_hosted_Integration_Runt.md>) · section 3/4 of [ORC format in Azure Data Factory and Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - This topic describes how to deal with ORC format in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/format-orc](https://learn.microsoft.com/en-us/azure/data-factory/format-orc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In mapping data flows, you can read and write to ORC format in the following data stores: [Azure Blob Storage](<../connector_azure_blob_storage/18_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Azure Data Lake Storage Gen1](<../connector_azure_data_lake_store/13_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/17_Mapping_data_flow_properties.md#mapping-data-flow-properties>) and [SFTP](<../connector_sftp/11_Mapping_data_flow_properties.md#mapping-data-flow-properties>), and you can read ORC format in [Amazon S3](<../connector_amazon_simple_storage_service/07_Mapping_data_flow_properties.md#mapping-data-flow-properties>).

You can point to ORC files either using ORC dataset or using an [inline dataset](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_source/01_Inline_datasets.md#inline-datasets>).

### Source properties

The below table lists the properties supported by an ORC source. You can edit these properties in the **Source options** tab.

When using inline dataset, you will see additional file settings, which are the same as the properties described in [dataset properties](#dataset-properties) section.

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Format | Format must be `orc` | yes | `orc` | format |
| Wild card paths | All files matching the wildcard path will be processed. Overrides the folder and file path set in the dataset. | no | String[] | wildcardPaths |
| Partition root path | For file data that is partitioned, you can enter a partition root path in order to read partitioned folders as columns | no | String | partitionRootPath |
| List of files | Whether your source is pointing to a text file that lists files to process | no | `true` or `false` | fileList |
| Column to store file name | Create a new column with the source file name and path | no | String | rowUrlColumn |
| After completion | Delete or move the files after processing. File path starts from the container root | no | Delete: `true` or `false` <br> Move: `[<from>, <to>]` | purgeFiles <br> moveFiles |
| Filter by last modified | Choose to filter files based upon when they were last altered | no | Timestamp | modifiedAfter <br> modifiedBefore |
| Allow no files found | If true, an error is not thrown if no files are found | no | `true` or `false` | ignoreNoFilesFound |

### Source example

The associated data flow script of an ORC source configuration is:

```
source(allowSchemaDrift: true,
    validateSchema: false,
    rowUrlColumn: 'fileName',
    format: 'orc') ~> OrcSource
```

### Sink properties

The below table lists the properties supported by an ORC sink. You can edit these properties in the **Settings** tab.

When using inline dataset, you will see additional file settings, which are the same as the properties described in [dataset properties](#dataset-properties) section.

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Format | Format must be `orc` | yes | `orc` | format |
| Clear the folder | If the destination folder is cleared prior to write | no | `true` or `false` | truncate |
| File name option | The naming format of the data written. By default, one file per partition in format `part-#####-tid-<guid>` | no | Pattern: String <br> Per partition: String[] <br> As data in column: String <br> Output to single file: `['<fileName>']` | filePattern <br> partitionFileNames <br> rowUrlColumn <br> partitionFileNames |

### Sink example

The associated data flow script of an ORC sink configuration is:

```
OrcSource sink(
    format: 'orc',
    filePattern:'output[n].orc',
    truncate: true,
    allowSchemaDrift: true,
    validateSchema: false,
    skipDuplicateMapInputs: true,
    skipDuplicateMapOutputs: true) ~> OrcSink
```
