---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_data_tool_metadata_driven/03_Control_tables"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool-metadata-driven"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build large-scale data copy pipelines with metadata-driven approach in copy data tool - Control tables

[← Update control table by copy data tool](<02_Update_control_table_by_copy_data.md>) · [Pipelines →](<04_Pipelines.md>) · section 3/4 of [Build large-scale data copy pipelines with metadata-driven approach in copy data tool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Provides information about the metadata-driven approach in ADF copy data tool
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool-metadata-driven](https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool-metadata-driven); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Main control table
Each row in control table contains the metadata for one object (for example, one table) to be copied.

| Column name | Description | 
|:--- |:--- |
| ID | Unique ID of the object to be copied. |
| SourceObjectSettings | Metadata of source dataset. It can be schema name, table name etc. Here is an [example](<../connector_azure_sql_database/04_Dataset_properties.md#dataset-properties>). |
| SourceConnectionSettingsName | The name of the source connection setting in connection control table. It is optional. |
| CopySourceSettings | Metadata of source property in copy activity. It can be query, partitions etc. Here is an [example](<../connector_azure_sql_database/05_Copy_activity_properties.md#azure-sql-database-as-the-source>). |
| SinkObjectSettings | Metadata of destination dataset. It can be file name, folder path, table name etc. Here is an [example](<../connector_azure_data_lake_storage/_index.md>). If dynamic folder path specified, the variable value will not be written here in control table. |
| SinkConnectionSettingsName | The name of the destination connection setting in connection control table. It is optional. |
| CopySinkSettings | Metadata of sink property in copy activity. It can be preCopyScript, tableOption etc. Here is an [example](<../connector_azure_sql_database/05_Copy_activity_properties.md#azure-sql-database-as-the-sink>). |
| CopyActivitySettings | Metadata of translator property in copy activity. It is used to define column mapping. |
| TopLevelPipelineName | Top Pipeline name, which can copy this object. |
| TriggerName | Trigger name, which can trigger the pipeline to copy this object. If debug run, the name is Sandbox. If manual execution, the name is Manual. If scheduled run, the name is the associated trigger name. It can be input multiple names. |
| DataLoadingBehaviorSettings |Full load vs. delta load. |
| TaskId | The order of objects to be copied following the TaskId in control table (ORDER BY [TaskId] DESC). If you have huge amounts of objects to be copied but only limited concurrent number of copied allowed, you can change the TaskId for each object to decide which objects can be copied earlier. The default value is 0. |
| CopyEnabled | Specify if the item is enabled in data ingestion process. Allowed values: 1 (enabled), 0 (disabled). Default value is 1. |

### Connection control table
Each row in control table contains one connection setting for the data store.

| Column name | Description | 
|:--- |:--- |
| Name | Name of the parameterized connection in main control table. |
| ConnectionSettings | The connection settings. It can be DB name, Server name and so on. |
