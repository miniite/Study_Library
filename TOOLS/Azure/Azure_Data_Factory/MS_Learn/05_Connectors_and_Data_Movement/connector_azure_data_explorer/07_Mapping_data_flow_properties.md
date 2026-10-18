---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_data_explorer/07_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from Azure Data Explorer using Azure Data Factory or Synapse Analytics - Mapping data flow properties

[← Copy activity properties](<06_Copy_activity_properties.md>) · [overview ↑](<_index.md>) · section 7/7 of [Copy data to or from Azure Data Explorer using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to copy or transform data in Azure Data Explorer by using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When transforming data in mapping data flow, you can read from and write to tables in Azure Data Explorer. For more information, see the [source transformation](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_source/_index.md>) and [sink transformation](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_sink/_index.md>) in mapping data flows. You can choose to use an Azure Data Explorer dataset or an [inline dataset](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_source/01_Inline_datasets.md#inline-datasets>) as source and sink type.

### Source transformation

The below table lists the properties supported by Azure Data Explorer source. You can edit these properties in the **Source options** tab.

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Table | If you select Table as input, data flow will fetch all the data from the table specified in the Azure Data Explorer dataset or in the source options when using inline dataset. | No | String | *(for inline dataset only)*<br>tableName |
| Query | A read-only request given in a [KQL format](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/). Use the custom KQL query as a reference.  | No | String | query |
| Timeout | The wait time before the query request times out. Default is '172000' (2 days)  | No | Integer | timeout |

#### Azure Data Explorer source script examples

When you use Azure Data Explorer dataset as source type, the associated data flow script is:

```
source(allowSchemaDrift: true,
	validateSchema: false,
	query: 'table | take 10',
	format: 'query') ~> AzureDataExplorerSource

```

If you use inline dataset, the associated data flow script is:

```
source(allowSchemaDrift: true,
    validateSchema: false,
    format: 'query',
    query: 'table | take 10',
    store: 'azuredataexplorer') ~> AzureDataExplorerSource

```

### Sink transformation

The below table lists the properties supported by Azure Data Explorer sink. You can edit these properties in the **Settings** tab. When using inline dataset, you'll see additional settings, which are the same as the properties described in [dataset properties](#dataset-properties) section. 

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Table action | Determines whether to recreate or remove all rows from the destination table prior to writing.<br>- **None**: No action will be done to the table.<br>- **Recreate**: The table will get dropped and recreated. Required if creating a new table dynamically.<br>- **Truncate**: All rows from the target table will get removed. | No | `true` or `false` | recreate<br/>truncate |
| Pre and Post SQL scripts | Specify multiple [Kusto control commands](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/#control-commands) scripts that will execute before (pre-processing) and after (post-processing) data is written to your sink database. | No | String | preSQLs; postSQLs |
| Timeout | The wait time before the query request times out. Default is '172000' (2 days) | No | Integer | timeout |

#### Azure Data Explorer sink script examples

When you use Azure Data Explorer dataset as sink type, the associated data flow script is:

```
IncomingStream sink(allowSchemaDrift: true,
	validateSchema: false,
	format: 'table',
	preSQLs:['pre SQL scripts'],
	postSQLs:['post SQL script'],
	skipDuplicateMapInputs: true,
	skipDuplicateMapOutputs: true) ~> AzureDataExplorerSink

```

If you use inline dataset, the associated data flow script is:

```
IncomingStream sink(allowSchemaDrift: true,
    validateSchema: false,
    format: 'table',
    store: 'azuredataexplorer',
    skipDuplicateMapInputs: true,
    skipDuplicateMapOutputs: true) ~> AzureDataExplorerSink

```

## Lookup activity properties

For more information about the properties, see [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Related content

* For a list of data stores that the copy activity supports as sources and sinks, see [supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).

* Learn more about how to [copy data from Azure Data Factory and Synapse Analytics to Azure Data Explorer](https://learn.microsoft.com/en-us/azure/data-explorer/data-factory-load-data).
