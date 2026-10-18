---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/format_delimited_text/03_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/format-delimited-text"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delimited text format in Azure Data Factory and Azure Synapse Analytics - Mapping data flow properties

[← Copy activity properties](<02_Copy_activity_properties.md>) · [overview ↑](<_index.md>) · section 3/3 of [Delimited text format in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - This topic describes how to deal with delimited text format in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/format-delimited-text](https://learn.microsoft.com/en-us/azure/data-factory/format-delimited-text); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In mapping data flows, you can read and write to delimited text format in the following data stores: [Azure Blob Storage](<../connector_azure_blob_storage/18_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Azure Data Lake Storage Gen1](<../connector_azure_data_lake_store/13_Mapping_data_flow_properties.md#mapping-data-flow-properties>), [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/17_Mapping_data_flow_properties.md#mapping-data-flow-properties>) and [SFTP](<../connector_sftp/11_Mapping_data_flow_properties.md#mapping-data-flow-properties>), and you can read delimited text format in [Amazon S3](<../connector_amazon_simple_storage_service/07_Mapping_data_flow_properties.md#mapping-data-flow-properties>).

### Inline dataset

Mapping data flows supports "inline datasets" as an option for defining your source and sink. An inline delimited dataset is defined directly inside your source and sink transformations and is not shared outside of the defined dataflow. It is useful for parameterizing dataset properties directly inside your data flow and can benefit from improved performance from shared ADF datasets.

When you are reading large numbers of source folders and files, you can improve the performance of data flow file discovery by setting the option "User projected schema" inside the Projection | Schema options dialog. This option turns off ADF's default schema auto-discovery and will greatly improve the performance of file discovery. Before setting this option, make sure to import the projection so that ADF has an existing schema for projection. This option does not work with schema drift.

### Source properties

The below table lists the properties supported by a delimited text source. You can edit these properties in the **Source options** tab.

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Wild card paths | All files matching the wildcard path will be processed. Overrides the folder and file path set in the dataset. | no | String[] | wildcardPaths |
| Partition root path | For file data that is partitioned, you can enter a partition root path in order to read partitioned folders as columns | no | String | partitionRootPath |
| List of files | Whether your source is pointing to a text file that lists files to process | no | `true` or `false` | fileList |
| Multiline rows | Does the source file contain rows that span multiple lines. Multiline values must be in quotes. | no `true` or `false` | multiLineRow |
| Column to store file name | Create a new column with the source file name and path | no | String | rowUrlColumn |
| After completion | Delete or move the files after processing. File path starts from the container root | no | Delete: `true` or `false` <br> Move: `['<from>', '<to>']` | purgeFiles <br> moveFiles |
| Filter by last modified | Choose to filter files based upon when they were last altered | no | Timestamp | modifiedAfter <br> modifiedBefore |
| Allow no files found | If true, an error is not thrown if no files are found | no | `true` or `false` | ignoreNoFilesFound |
| Maximum columns | The default value is 20480. Customize this value when the column number is over 20480 | no | Integer | maxColumns |

> **Note**
> Data flow sources support for list of files is limited to 1024 entries in your file. To include more files, use wildcards in your file list.

### Source example

The below image is an example of a delimited text source configuration in mapping data flows.

![DelimitedText source](<../../_media/delimited_text_source_8227b3.png>)

The associated data flow script is:

```
source(
    allowSchemaDrift: true,
	validateSchema: false,
	ignoreNoFilesFound: false,
	multiLineRow: true,
	wildcardPaths:['*.csv']) ~> CSVSource
```

> **Note**
> Data flow sources support a limited set of Linux globbing that is supported by Hadoop file systems

### Sink properties

The below table lists the properties supported by a delimited text sink. You can edit these properties in the **Settings** tab.

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Clear the folder | If the destination folder is cleared prior to write | no | `true` or `false` | truncate |
| File name option | The naming format of the data written. By default, one file per partition in format `part-#####-tid-<guid>` | no | Pattern: String <br> Per partition: String[] <br> Name file as column data: String <br> Output to single file: `['<fileName>']` <br> Name folder as column data: String | filePattern <br> partitionFileNames <br> rowUrlColumn <br> partitionFileNames <br> rowFolderUrlColumn |
| Quote all | Enclose all values in quotes | no | `true` or `false` | quoteAll |
| Header | Add customer headers to output files | no | `[<string array>]` | header |

### Sink example

The below image is an example of a delimited text sink configuration in mapping data flows.

![DelimitedText sink](<../../_media/delimited_text_sink_7f04e3.png>)

The associated data flow script is:

```
CSVSource sink(allowSchemaDrift: true,
    validateSchema: false,
    truncate: true,
    skipDuplicateMapInputs: true,
    skipDuplicateMapOutputs: true) ~> CSVSink
```

## Related connectors and formats

Here are some common connectors and formats related to the delimited text format:

- [Azure Blob Storage](<../connector_azure_blob_storage/_index.md>)
- [Binary format](<../format_binary/_index.md>)
- [Dataverse](<../connector_dynamics_crm_office_365/_index.md>)
- [Delta format](<../format_delta.md>)
- [Excel format](<../format_excel/_index.md>)
- [File System](<../connector_file_system/_index.md>)
- [FTP](<../connector_ftp/_index.md>)
- [HTTP](<../connector_http/_index.md>)
- [JSON format](<../format_json/_index.md>)
- [Parquet format](<../format_parquet/_index.md>)

## Related content

- [Data type mapping in dataset schemas](<../copy_activity_schema_and_type_mapping/02_Data_type_mapping.md#data-type-mapping>)
- [Copy activity overview](<../copy_activity_overview/_index.md>)
- [Mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>)
- [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)
- [GetMetadata activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>)
