---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/09_Change_Data_Capture/concepts_change_data_capture/03_Checkpoint"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/09_Change_Data_Capture"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-change-data-capture"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture in Azure Data Factory and Azure Synapse Analytics - Checkpoint

[← Best Practices](<02_Best_Practices.md>) · [overview ↑](<_index.md>) · section 3/3 of [Change data capture in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about change data capture in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-change-data-capture](https://learn.microsoft.com/en-us/azure/data-factory/concepts-change-data-capture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you enable native change data capture or auto incremental extraction options in ADF mapping data flow, ADF helps you to manage the checkpoint to make sure each activity run automatically only reads the source data that has changed since the last time the pipeline run.  By default, the checkpoint is coupled with your pipeline and activity name.  If you change your pipeline name or activity name, the checkpoint will be reset, which leads you to start from beginning or get changes from now in the next run. If you do want to change the pipeline name or activity name but still keep the checkpoint to get changed data from the last run automatically, use your own [Checkpoint key](<../../07_Mapping_Data_Flows_and_Transforms/control_flow_execute_data_flow_activity/02_Type_properties.md#checkpoint-key>) in data flow activity to achieve that. The [naming rule](<../../04_Core_Concepts/naming_rules.md>) of your own checkpoint key is same as linked services, datasets, pipelines, and data flows. 

When you debug the pipeline, this feature works the same. The checkpoint is reset when you refresh your browser during the debug run. After you're satisfied with the pipeline result from debug run, you can go ahead to publish and trigger the pipeline. At the moment when you first time trigger your published pipeline, it automatically restarts from the beginning or gets changes from now on.

In the monitoring section, you always have the chance to rerun a pipeline. When you're doing so, the changed data is always captured from the previous checkpoint of your selected pipeline run.

## Tutorials

The following are the tutorials to start the change data capture in Azure Data Factory and Azure Synapse Analytics.

- [SAP CDC tutorial in ADF](<../../10_SAP_Knowledge_Center/sap_change_data_capture_introduction_architec/02_SAP_CDC_capabilities.md#sap-cdc-capabilities>)
- [Incrementally copy data from a source data store to a destination data store tutorials](<../../03_Tutorials/tutorial_incremental_copy_overview.md>)

## Templates

The following are the templates to use the change data capture in Azure Data Factory and Azure Synapse Analytics.

- [Replicate multiple objects from SAP via SAP CDC](<../../13_Authoring_Deployment_and_Scenarios/solution_template_replicate_multiple_objects.md>)

## Related content

- [Learn how to use the checkpoint key in the data flow activity](<../../07_Mapping_Data_Flows_and_Transforms/control_flow_execute_data_flow_activity/_index.md>).
- [Learn about the ADF Change Data Capture resource](<../concepts_change_data_capture_resource.md>).
- [Walk through building a top-level CDC artifact](<../../13_Authoring_Deployment_and_Scenarios/how_to_change_data_capture_resource/_index.md>).
