---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/format_parquet/04_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/format-parquet"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parquet format in Azure Data Factory and Azure Synapse Analytics - Mapping data flow properties

[← Copy activity properties](<03_Copy_activity_properties.md>) · [Data type mapping for Parquet →](<05_Data_type_mapping_for_Parquet.md>) · section 4/5 of [Parquet format in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - This topic describes how to deal with Parquet format in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/format-parquet](https://learn.microsoft.com/en-us/azure/data-factory/format-parquet); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In mapping data flows, you can read and write to parquet format in the following data stores: [Azure Blob Storage](<../connector_azure_blob_storage/18_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Azure Data Lake Storage Gen1](<../connector_azure_data_lake_store/13_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/17_Mapping_data_flow_properties.md#mapping-data-flow-properties>) and [SFTP](<../connector_sftp/11_Mapping_data_flow_properties.md#mapping-data-flow-properties>), and you can read parquet format in [Amazon S3](<../connector_amazon_simple_storage_service/07_Mapping_data_flow_properties.md#mapping-data-flow-properties>).

### Source properties

The below table lists the properties supported by a parquet source. You can edit these properties in the **Source options** tab.

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Format | Format must be `parquet` | yes | `parquet` | format |
| Wild card paths | All files matching the wildcard path will be processed. Overrides the folder and file path set in the dataset. | no | String[] | wildcardPaths |
| Partition root path | For file data that is partitioned, you can enter a partition root path in order to read partitioned folders as columns | no | String | partitionRootPath |
| List of files | Whether your source is pointing to a text file that lists files to process | no | `true` or `false` | fileList |
| Column to store file name | Create a new column with the source file name and path | no | String | rowUrlColumn |
| After completion | Delete or move the files after processing. File path starts from the container root | no | Delete: `true` or `false` <br> Move: `[<from>, <to>]` | purgeFiles <br> moveFiles |
| Filter by last modified | Choose to filter files based upon when they were last altered | no | Timestamp | modifiedAfter <br> modifiedBefore |
| Allow no files found | If true, an error is not thrown if no files are found | no | `true` or `false` | ignoreNoFilesFound |

### Source example

The below image is an example of a parquet source configuration in mapping data flows.

![Parquet source](<../../_media/parquet_source_ac03ee.png>)

The associated data flow script is:

```
source(allowSchemaDrift: true,
    validateSchema: false,
    rowUrlColumn: 'fileName',
    format: 'parquet') ~> ParquetSource
```

### Sink properties

The below table lists the properties supported by a parquet sink. You can edit these properties in the **Settings** tab.

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Format | Format must be `parquet` | yes | `parquet` | format |
| Clear the folder | If the destination folder is cleared prior to write | no | `true` or `false` | truncate |
| File name option | The naming format of the data written. By default, one file per partition in format `part-#####-tid-<guid>` | no | Pattern: String <br> Per partition: String[] <br> As data in column: String <br> Output to single file: `['<fileName>']` | filePattern <br> partitionFileNames <br> rowUrlColumn <br> partitionFileNames |

### Sink example

The below image is an example of a parquet sink configuration in mapping data flows.

![Parquet sink](<../../_media/parquet_sink_5ec896.png>)

The associated data flow script is:

```
ParquetSource sink(
    format: 'parquet',
    filePattern:'output[n].parquet',
    truncate: true,
    allowSchemaDrift: true,
    validateSchema: false,
    skipDuplicateMapInputs: true,
    skipDuplicateMapOutputs: true) ~> ParquetSink
```
