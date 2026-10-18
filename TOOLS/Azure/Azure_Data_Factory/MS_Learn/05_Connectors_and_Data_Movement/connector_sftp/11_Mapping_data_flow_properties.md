---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_sftp/11_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-sftp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in SFTP server using Azure Data Factory or Azure Synapse Analytics - Mapping data flow properties

[← Copy activity properties - File list examples](<10_Copy_activity_properties_File_list.md>) · [Legacy models →](<12_Legacy_models.md>) · section 11/12 of [Copy and transform data in SFTP server using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - Learn how to copy data from and to SFTP server, and transform data in SFTP server using Azure Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-sftp](https://learn.microsoft.com/en-us/azure/data-factory/connector-sftp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you're transforming data in mapping data flows, you can read and write files from SFTP in the following formats:

- [Avro](<../format_avro/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [Delimited text](<../format_delimited_text/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [Excel](<../format_excel/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [JSON](<../format_json/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [ORC](<../format_orc/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [Parquet](<../format_parquet/04_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [XML](<../format_xml/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)

Format-specific settings are located in the documentation for each format. For more information, see [Source transformation in mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_source/_index.md>) and [Sink transformation in mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_sink/_index.md>).

> [!Note]
> Mapping data flow doesn't support SSH host key validation.

> [!Note]
> To access an on-premises SFTP server, you need to use Azure Data Factory or Synapse workspace [Managed Virtual Network](<../../12_Security/managed_virtual_network_private_endpoint/_index.md>) by using a private endpoint. For detailed steps, see this [tutorial](<../../03_Tutorials/tutorial_managed_virtual_network_on_premise_s/_index.md>).

### Source transformation

The following table lists the properties supported by the SFTP source. You can edit these properties in the **Source options** tab. When you use an inline dataset, you see additional settings, which are the same as the properties described in the [dataset properties](#dataset-properties) section. 

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Wildcard path | Using a wildcard pattern instructs the service to loop through each matching folder and file in a single source transformation. This method is an effective way to process multiple files within a single flow. | No | String[] | wildcardPaths  |
| Partition Root Path | If you have partitioned folders in your file source with  a ```key=value``` format (for example, `year=2019`), then you can assign the top level of that partition folder tree to a column name in your data flow data stream.  | No | String | partitionRootPath  |
| Allow no files found | If true, the service doesn't throw an error if it doesn't find any files. | No | `true` or `false` | ignoreNoFilesFound  |
| List of files |This is a file set. Create a text file that includes a list of relative path files to process. Point to this text file.  | No | `true` or `false` | fileList  |
| Column to store file name | Store the name of the source file in a column in your data. Enter a new column name here to store the file name string.  | No | String | rowUrlColumn |
| After completion | Choose to do nothing with the source file after the data flow runs, delete the source file, or move the source file. The paths for the move are relative. | No | Delete: `true` or `false` <br> Move: `['<from>', '<to>']` | purgeFiles<br/>moveFiles |
| Filter by last modified | You can filter which files you process by specifying a date range of when they were last modified. All date-times are in UTC. | No | Timestamp | modifiedAfter<br/> modifiedBefore |

#### SFTP source script example

When you use SFTP dataset as source type, the associated data flow script is:

```
source(allowSchemaDrift: true,
	validateSchema: false,
	ignoreNoFilesFound: true,
	purgeFiles: true,
	fileList: true,
	modifiedAfter: (toTimestamp(1647388800000L)),
	modifiedBefore: (toTimestamp(1647561600000L)),
	partitionRootPath: 'partdata',
	wildcardPaths:['partdata/**/*.csv']) ~> SFTPSource
```

### Sink transformation

The following table lists the properties supported by the SFTP sink. You can edit these properties in the **Settings** tab. When you use an inline dataset, you see additional settings, which are the same as the properties described in the [dataset properties](#dataset-properties) section. 

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Clear the folder |Determines whether or not the destination folder gets cleared before the data is written. | No | `true` or `false` | truncate |
| File name option | The naming format of the data written. By default, one file per partition in format `part-#####-tid-<guid>`. | No | Pattern: String <br> Per partition: String[] <br> Name file as column data: String <br> Name folder as column data: String <br>Output to single file: `['<fileName>']`  | filePattern <br> partitionFileNames <br> rowUrlColumn <br> rowFolderUrlColumn<br> partitionFileNames |
| Quote all | Determines whether to enclose all values in quotes. | No | `true` or `false` | quoteAll |

#### SFTP sink script example

When you use SFTP dataset as sink type, the associated data flow script is:

```
IncomingStream sink(allowSchemaDrift: true,
	validateSchema: false,
	filePattern:'loans[n].csv',
	truncate: true,
	skipDuplicateMapInputs: true,
	skipDuplicateMapOutputs: true) ~> SFTPSink
```

## Lookup activity properties

For information about Lookup activity properties, see [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## GetMetadata activity properties

For information about GetMetadata activity properties, see [GetMetadata activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>).

## Delete activity properties

For information about Delete activity properties, see [Delete activity](<../delete_activity/_index.md>).
