---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/control_flow_execute_data_flow_activity/05_Monitoring_the_Data_Flow_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-execute-data-flow-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data Flow activity in Azure Data Factory and Azure Synapse Analytics - Monitoring the Data Flow activity

[← Parameterizing Data Flows](<04_Parameterizing_Data_Flows.md>) · [overview ↑](<_index.md>) · section 5/5 of [Data Flow activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - How to execute data flows from inside an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-execute-data-flow-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-execute-data-flow-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Data Flow activity has a special monitoring experience where you can view partitioning, stage time, and data lineage information. Open the monitoring pane via the eyeglasses icon under **Actions**. For more information, see [Monitoring Data Flows](<../concepts_data_flow_monitoring.md>).

### Use Data Flow activity results in a subsequent activity

The data flow activity outputs metrics regarding the number of rows written to each sink and rows read from each source. These results are returned in the `output` section of the activity run result. The metrics returned are in the format of the below json.

``` json
{
    "runStatus": {
        "metrics": {
            "<your sink name1>": {
                "rowsWritten": <number of rows written>,
                "sinkProcessingTime": <sink processing time in ms>,
                "sources": {
                    "<your source name1>": {
                        "rowsRead": <number of rows read>
                    },
                    "<your source name2>": {
                        "rowsRead": <number of rows read>
                    },
                    ...
                }
            },
            "<your sink name2>": {
                ...
            },
            ...
        }
    }
}
```

For example, to get to number of rows written to a sink named 'sink1' in an activity named 'dataflowActivity', use `@activity('dataflowActivity').output.runStatus.metrics.sink1.rowsWritten`.

To get the number of rows read from a source named 'source1' that was used in that sink, use `@activity('dataflowActivity').output.runStatus.metrics.sink1.sources.source1.rowsRead`.

> **Note**
> If a sink has zero rows written, it won't show up in metrics. Existence can be verified using the `contains` function. For example, `contains(activity('dataflowActivity').output.runStatus.metrics, 'sink1')` checks whether any rows were written to sink1.

## Related content

See supported control flow activities: 

- [If Condition Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_if_condition_activity/_index.md>)
- [Execute Pipeline Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_execute_pipeline_activity.md>)
- [For Each Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_for_each_activity/_index.md>)
- [Get Metadata Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>)
- [Lookup Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)
- [Web Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_web_activity/_index.md>)
- [Until Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_until_activity/_index.md>)
