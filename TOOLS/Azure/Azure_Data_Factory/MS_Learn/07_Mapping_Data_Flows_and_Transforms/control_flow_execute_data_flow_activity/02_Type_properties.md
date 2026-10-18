---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/control_flow_execute_data_flow_activity/02_Type_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-execute-data-flow-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data Flow activity in Azure Data Factory and Azure Synapse Analytics - Type properties

[← Create a Data Flow activity with UI](<01_Create_a_Data_Flow_activity_with_U.md>) · [Sink properties →](<03_Sink_properties.md>) · section 2/5 of [Data Flow activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - How to execute data flows from inside an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-execute-data-flow-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-execute-data-flow-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Property | Description | Allowed values | Required
-------- | ----------- | -------------- | --------
dataflow | The reference to the Data Flow being executed | DataFlowReference | Yes
integrationRuntime | The compute environment the data flow runs on. If not specified, the autoresolve Azure integration runtime is used. | IntegrationRuntimeReference | No
compute.coreCount | The number of cores used in the spark cluster. Can only be specified if the autoresolve Azure Integration runtime is used | 8, 16, 32, 48, 80, 144, 272 | No
compute.computeType | The type of compute used in the spark cluster. Can only be specified if the autoresolve Azure Integration runtime is used | "General" | No
staging.linkedService | If you're using an Azure Synapse Analytics source or sink, specify the storage account used for PolyBase staging.<br/><br/>If your Azure Storage is configured with VNet service endpoint, you must use managed identity authentication with "allow trusted Microsoft service" enabled on storage account, refer to [Impact of using VNet Service Endpoints with Azure storage](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/vnet-service-endpoint-rule-overview#impact-of-using-virtual-network-service-endpoints-with-azure-storage). Also learn the needed configurations for [Azure Blob](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>) and [Azure Data Lake Storage Gen2](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>) respectively.<br/> | LinkedServiceReference | Only if the data flow reads or writes to an Azure Synapse Analytics
staging.folderPath | If you're using an Azure Synapse Analytics source or sink, the folder path in blob storage account used for PolyBase staging | String | Only if the data flow reads or writes to Azure Synapse Analytics
traceLevel | Set logging level of your data flow activity execution | Fine, Coarse, None | No

![Execute Data Flow](<../../_media/activity_data_flow_b05da4.png>)

### Dynamically size data flow compute at runtime

The Core Count and Compute Type properties can be set dynamically to adjust to the size of your incoming source data at runtime. Use pipeline activities like Lookup or Get Metadata in order to find the size of the source dataset data. Then, use Add Dynamic Content in the Data Flow activity properties. You can choose small, medium, or large compute sizes. Optionally, pick "Custom" and configure the compute types and number of cores manually.

![Dynamic Data Flow](<../../_media/dyna1_676d0b.png>)

[Here's a brief video tutorial explaining this technique](https://www.youtube.com/watch?v=jWSkJdtiJNM)

### Data Flow integration runtime

Choose which Integration Runtime to use for your Data Flow activity execution. By default, the service uses the autoresolve Azure Integration runtime with four worker cores. This IR has a general purpose compute type and runs in the same region as your service instance. For operationalized pipelines, it's highly recommended that you create your own Azure Integration Runtimes that define specific regions, compute type, core counts, and TTL for your data flow activity execution.

A minimum compute type of General Purpose with an 8+8 (16 total v-cores) configuration and a 10-minute Time to live (TTL) is the minimum recommendation for most production workloads. By setting a small TTL, the Azure IR can maintain a warm cluster that won't incur the several minutes of start time for a cold cluster. For more information, see [Azure integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>).

![Azure Integration Runtime](<../../_media/ir_new_d20a8e.png>)

> **Important**
> The Integration Runtime selection in the Data Flow activity only applies to *triggered executions* of your pipeline. Debugging your pipeline with data flows runs on the cluster specified in the debug session.

### PolyBase

If you're using an Azure Synapse Analytics as a sink or source, you must choose a staging location for your PolyBase batch load. PolyBase allows for batch loading in bulk instead of loading the data row-by-row. PolyBase drastically reduces the load time into Azure Synapse Analytics.

## Checkpoint key

When using the change capture option for data flow sources, ADF maintains and manages the checkpoint for you automatically. The default checkpoint key is a hash of the data flow name and the pipeline name. If you're using a dynamic pattern for your source tables or folders, you may wish to override this hash and set your own checkpoint key value here.

## Logging level

If you don't require every pipeline execution of your data flow activities to fully log all verbose telemetry logs, you can optionally set your logging level to "Basic" or "None". When executing your data flows in "Verbose" mode (default), you're requesting the service to fully log activity at each individual partition level during your data transformation. This can be an expensive operation, so only enabling verbose when troubleshooting can improve your overall data flow and pipeline performance. "Basic" mode only logs transformation durations while "None" only provides a summary of durations.

![Logging level](<../../_media/logging_b437e6.png>)
