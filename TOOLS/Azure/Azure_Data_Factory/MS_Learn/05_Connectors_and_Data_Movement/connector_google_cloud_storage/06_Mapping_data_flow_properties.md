---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_google_cloud_storage/06_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-google-cloud-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Google Cloud Storage using Azure Data Factory or Synapse Analytics - Mapping data flow properties

[← Copy activity properties](<05_Copy_activity_properties.md>) · [overview ↑](<_index.md>) · section 6/6 of [Copy data from Google Cloud Storage using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about how to copy data from Google Cloud Storage to supported sink data stores using Azure Data Factory or Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-google-cloud-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-google-cloud-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you're transforming data in mapping data flows, you can read files from Google Cloud Storage in the following formats:

- [Avro](<../format_avro/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [Delta](<../format_delta.md#mapping-data-flow-properties>)
- [CDM](<../format_common_data_model.md#mapping-data-flow-properties>)
- [Delimited text](<../format_delimited_text/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [Excel](<../format_excel/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [JSON](<../format_json/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [ORC](<../format_orc/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [Parquet](<../format_parquet/04_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
- [XML](<../format_xml/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)

Format specific settings are located in the documentation for that format. For more information, see [Source transformation in mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_source/_index.md>).

### Source transformation

In source transformation, you can read from a container, folder, or individual file in Google Cloud Storage. Use the **Source options** tab to manage how the files are read. 

![Screenshot of Source options.](<../../_media/source_options_1_f9cdda.png>)

**Wildcard paths:** Using a wildcard pattern will instruct the service to loop through each matching folder and file in a single source transformation. This is an effective way to process multiple files within a single flow. Add multiple wildcard matching patterns with the plus sign that appears when you hover over your existing wildcard pattern.

From your source container, choose a series of files that match a pattern. Only a container can be specified in the dataset. Your wildcard path must therefore also include your folder path from the root folder.

Wildcard examples:

- `*` Represents any set of characters.
- `**` Represents recursive directory nesting.
- `?` Replaces one character.
- `[]` Matches one or more characters in the brackets.

- `/data/sales/**/*.csv` Gets all .csv files under /data/sales.
- `/data/sales/20??/**/` Gets all files in the 20th century.
- `/data/sales/*/*/*.csv` Gets .csv files two levels under /data/sales.
- `/data/sales/2004/*/12/[XY]1?.csv` Gets all .csv files in December 2004 starting with X or Y prefixed by a two-digit number.

**Partition root path:** If you have partitioned folders in your file source with  a `key=value` format (for example, `year=2019`), then you can assign the top level of that partition folder tree to a column name in your data flow's data stream.

First, set a wildcard to include all paths that are the partitioned folders plus the leaf files that you want to read.

![Screenshot of partition source file settings.](<../../_media/part_file_2_6a3c3d.png>)

Use the **Partition root path** setting to define what the top level of the folder structure is. When you view the contents of your data via a data preview, you'll see that the service will add the resolved partitions found in each of your folder levels.

![Screenshot of partition root path.](<../../_media/partfile1_41b766.png>)

**List of files:** This is a file set. Create a text file that includes a list of relative path files to process. Point to this text file.

**Column to store file name:** Store the name of the source file in a column in your data. Enter a new column name here to store the file name string.

**After completion:** Choose to do nothing with the source file after the data flow runs, delete the source file, or move the source file. The paths for the move are relative.

To move source files to another location post-processing, first select "Move" for file operation. Then, set the "from" directory. If you're not using any wildcards for your path, then the "from" setting will be the same folder as your source folder.

If you have a source path with wildcard, your syntax will look like this:

`/data/sales/20??/**/*.csv`

You can specify "from" as:

`/data/sales`

And you can specify "to" as:

`/backup/priorSales`

In this case, all files that were sourced under `/data/sales` are moved to `/backup/priorSales`.

> **Note**
> File operations run only when you start the data flow from a pipeline run (a pipeline debug or execution run) that uses the Execute Data Flow activity in a pipeline. File operations *don't* run in Data Flow debug mode.

**Filter by last modified:** You can filter which files you process by specifying a date range of when they were last modified. All datetimes are in UTC.

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## GetMetadata activity properties

To learn details about the properties, check [GetMetadata activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>).

## Delete activity properties

To learn details about the properties, check [Delete activity](<../delete_activity/_index.md>).

## Legacy models

If you were using an Amazon S3 connector to copy data from Google Cloud Storage, it's still supported as is for backward compatibility. We suggest that you use the new model mentioned earlier. The authoring UI has switched to generating the new model.

## Related content

For a list of data stores that the Copy activity supports as sources and sinks, see [Supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
