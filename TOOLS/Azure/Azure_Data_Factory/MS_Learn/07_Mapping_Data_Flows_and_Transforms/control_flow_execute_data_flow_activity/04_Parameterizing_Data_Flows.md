---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/control_flow_execute_data_flow_activity/04_Parameterizing_Data_Flows"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-execute-data-flow-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data Flow activity in Azure Data Factory and Azure Synapse Analytics - Parameterizing Data Flows

[← Sink properties](<03_Sink_properties.md>) · [Monitoring the Data Flow activity →](<05_Monitoring_the_Data_Flow_activity.md>) · section 4/5 of [Data Flow activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - How to execute data flows from inside an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-execute-data-flow-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-execute-data-flow-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Parameterized datasets

If your data flow uses parameterized datasets, set the parameter values in the **Settings** tab.

![Execute Data Flow Parameters](<../../_media/params_9cbe84.png>)

### Parameterized data flows

If your data flow is parameterized, set the dynamic values of the data flow parameters in the **Parameters** tab. You can use either the pipeline expression language or the data flow expression language to assign dynamic or literal parameter values. For more information, see [Data Flow Parameters](<../../06_Control_Flow_Parameters_and_Triggers/parameters_data_flow.md>).

### Parameterized compute properties.

You can parameterize the core count or compute type if you use the autoresolve Azure Integration runtime and specify values for compute.coreCount and compute.computeType.

![Execute Data Flow Parameter Example](<../../_media/parameterize_compute_5fbbc5.png>)

## Pipeline debug of Data Flow activity

To execute a debug pipeline run with a Data Flow activity, you must switch on data flow debug mode via the **Data Flow Debug** slider on the top bar. Debug mode lets you run the data flow against an active Spark cluster. For more information, see [Debug Mode](<../concepts_data_flow_debug_mode/_index.md>).

![Screenshot that shows where is the Debug button](<../../_media/debug_button_3_dc343f.png>)

The debug pipeline runs against the active debug cluster, not the integration runtime environment specified in the Data Flow activity settings. You can choose the debug compute environment when starting up debug mode.
