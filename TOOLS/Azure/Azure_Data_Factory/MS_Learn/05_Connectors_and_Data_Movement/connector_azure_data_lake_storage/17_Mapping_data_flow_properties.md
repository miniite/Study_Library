---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/17_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Data Lake Storage Gen2 using Azure Data Factory or Azure Synapse Analytics - Mapping data flow properties

[← Preserve metadata during copy](<16_Preserve_metadata_during_copy.md>) · [Legacy models →](<18_Legacy_models.md>) · section 17/19 of [Copy and transform data in Azure Data Lake Storage Gen2 using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/19)** - Learn how to copy data to and from Azure Data Lake Storage Gen2, and transform data in Azure Data Lake Storage Gen2 using Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you're transforming data in mapping data flows, you can read and write files from Azure Data Lake Storage Gen2 in the following formats:
* [Avro](<../format_avro/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
* [Common Data Model](<../format_common_data_model.md#mapping-data-flow-properties>)
* [Delimited text](<../format_delimited_text/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
* [Delta](<../format_delta.md#mapping-data-flow-properties>)
* [Excel](<../format_excel/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
* [JSON](<../format_json/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)
* [Parquet](<../format_parquet/04_Mapping_data_flow_properties.md#mapping-data-flow-properties>)

Format specific settings are located in the documentation for that format. For more information, see [Source transformation in mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_source/_index.md>) and [Sink transformation in mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_sink/_index.md>).

### Source transformation

In the source transformation, you can read from a container, folder, or individual file in Azure Data Lake Storage Gen2. The **Source options** tab lets you manage how the files get read. 

![Screenshot of source options tab in mapping data flow source transformation.](<../../_media/source_options_1_f9cdda.png>)

**Wildcard path:** Using a wildcard pattern will instruct ADF to loop through each matching folder and file in a single Source transformation. This is an effective way to process multiple files within a single flow. Add multiple wildcard matching patterns with the + sign that appears when hovering over your existing wildcard pattern.

From your source container, choose a series of files that match a pattern. Only container can be specified in the dataset. Your wildcard path must therefore also include your folder path from the root folder.

Wildcard examples:

* ```*``` Represents any set of characters
* ```**``` Represents recursive directory nesting
* ```?``` Replaces one character
* ```[]``` Matches one of more characters in the brackets

* ```/data/sales/**/*.csv``` Gets all csv files under /data/sales
* ```/data/sales/20??/**/``` Gets all files in the 20th century
* ```/data/sales/*/*/*.csv``` Gets csv files two levels under /data/sales
* ```/data/sales/2004/*/12/[XY]1?.csv``` Gets all csv files in 2004 in December starting with X or Y prefixed by a two-digit number

**Partition Root Path:** If you have partitioned folders in your file source with  a ```key=value``` format (for example, year=2019), then you can assign the top level of that partition folder tree to a column name in your data flow data stream.

First, set a wildcard to include all paths that are the partitioned folders plus the leaf files that you wish to read.

![Screenshot of partition source file settings in mapping data flow source transformation.](<../../_media/part_file_2_6a3c3d.png>)

Use the Partition Root Path setting to define what the top level of the folder structure is. When you view the contents of your data via a data preview, you'll see that ADF will add the resolved partitions found in each of your folder levels.

![Partition root path](<../../_media/partfile1_41b766.png>)

**List of files:** This is a file set. Create a text file that includes a list of relative path files to process. Point to this text file.

**Column to store file name:** Store the name of the source file in a column in your data. Enter a new column name here to store the file name string.

**After completion:** Choose to do nothing with the source file after the data flow runs, delete the source file, or move the source file. The paths for the move are relative.

To move source files to another location post-processing, first select "Move" for file operation. Then, set the "from" directory. If you're not using any wildcards for your path, then the "from" setting will be the same folder as your source folder.

If you have a source path with wildcard, your syntax will look like this below:

`/data/sales/20??/**/*.csv`

You can specify "from" as

`/data/sales`

And "to" as

`/backup/priorSales`

In this case, all files that were sourced under /data/sales are moved to /backup/priorSales.

> **Note**
> File operations run only when you start the data flow from a pipeline run (a pipeline debug or execution run) that uses the Execute Data Flow activity in a pipeline. File operations *don't* run in Data Flow debug mode.

**Filter by last modified:** You can filter which files you process by specifying a date range of when they were last modified. All date-times are in UTC. 

**Enable change data capture:** If true, you'll get new or changed files only from the last run. Initial load of full snapshot data will always be gotten in the first run, followed by capturing new or changed files only in next runs. For more information, see [Change data capture](#change-data-capture).

![Screenshot showing Enable change data capture.](<../../_media/enable_change_data_capture_3a83ab.png>)

### Sink properties

In the sink transformation, you can write to either a container or folder in Azure Data Lake Storage Gen2. The **Settings** tab lets you manage how the files get written.

![sink options](<../../_media/file_sink_settings_500a89.png>)

**Clear the folder:** Determines whether or not the destination folder gets cleared before the data is written.

**File name option:** Determines how the destination files are named in the destination folder. The file name options are:
   * **Default**: Allow Spark to name files based on PART defaults.
   * **Pattern**: Enter a pattern that enumerates your output files per partition. For example, **loans[n].csv** will create loans1.csv, loans2.csv, and so on.
   * **Per partition**: Enter one file name per partition.
   * **As data in column**: Set the output file to the value of a column. The path is relative to the dataset container, not the destination folder. If you have a folder path in your dataset, it will be overridden.
   * **Output to a single file**: Combine the partitioned output files into a single named file. The path is relative to the dataset folder. Be aware that the merge operation can possibly fail based upon node size. This option isn't recommended for large datasets.

**Quote all:** Determines whether to enclose all values in quotes
    
### ```umask```

You can optionally set the ```umask``` for files using POSIX read, write, execute flags for owner, user, and group.
    
### Pre-processing and post-processing commands
    
You can optionally execute Hadoop filesystem commands before or after writing to an ADLS Gen2 sink. The following commands are supported:
    
* ```cp```
* ```mv```
* ```rm```
* ```mkdir```

Examples:

* ```mkdir /folder1```
* ```mkdir -p folder1```
* ```mv /folder1/*.* /folder2/```
* ```cp /folder1/file1.txt /folder2```
* ```rm -r /folder1```

Parameters are also supported through expression builder, for example:

`mkdir -p {$tempPath}/commands/c1/c2`
`mv {$tempPath}/commands/*.* {$tempPath}/commands/c1/c2`

By default, folders are created as user/root. Refer to the top level container with ‘/’.

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## GetMetadata activity properties

To learn details about the properties, check [GetMetadata activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>)

## Delete activity properties

To learn details about the properties, check [Delete activity](<../delete_activity/_index.md>)
