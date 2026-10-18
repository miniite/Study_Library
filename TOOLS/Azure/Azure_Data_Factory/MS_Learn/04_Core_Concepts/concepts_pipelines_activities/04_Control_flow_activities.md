---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_pipelines_activities/04_Control_flow_activities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipelines and activities in Azure Data Factory and Azure Synapse Analytics - Control flow activities

[← Data transformation activities](<03_Data_transformation_activities.md>) · [Creating a pipeline with UI →](<05_Creating_a_pipeline_with_UI.md>) · section 4/10 of [Pipelines and activities in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how to use pipelines and activities in Azure Data Factory and Azure Synapse Analytics to create data-driven workflows for data movement and processing scenarios.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following control flow activities are supported:

Control activity | Description
---------------- | -----------
[Append Variable](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_append_variable_activity.md>) | Add a value to an existing array variable.
[Execute Pipeline](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_execute_pipeline_activity.md>) | Execute Pipeline activity allows a Data Factory or Synapse pipeline to invoke another pipeline.
[Filter](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_filter_activity.md>) | Apply a filter expression to an input array
[For Each](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_for_each_activity/_index.md>) | ForEach Activity defines a repeating control flow in your pipeline. This activity is used to iterate over a collection and executes specified activities in a loop. The loop implementation of this activity is similar to the Foreach looping structure in programming languages.
[Get Metadata](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>) | GetMetadata activity can be used to retrieve metadata of any data in a Data Factory or Synapse pipeline.
[If Condition Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_if_condition_activity/_index.md>) | The If Condition can be used to branch based on condition that evaluates to true or false. The If Condition activity provides the same functionality that an if statement provides in programming languages. It evaluates a set of activities when the condition evaluates to `true` and another set of activities when the condition evaluates to `false.`
[Lookup Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>) | Lookup Activity can be used to read or look up a record/ table name/ value from any external source. This output can further be referenced by succeeding activities.
[Set Variable](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_set_variable_activity.md>) | Set the value of an existing variable.
[Until Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_until_activity/_index.md>) | Implements Do-Until loop that is similar to Do-Until looping structure in programming languages. It executes a set of activities in a loop until the condition associated with the activity evaluates to true. You can specify a time-out value for the until activity.
[Validation Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_validation_activity.md>) | Ensure a pipeline only continues execution if a reference dataset exists, meets a specified criteria, or a time-out is reached.
[Wait Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_wait_activity.md>) | When you use a Wait activity in a pipeline, the pipeline waits for the specified time before continuing with execution of subsequent activities.
[Web Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_web_activity/_index.md>) | Web Activity can be used to call a custom REST endpoint from a pipeline. You can pass datasets and linked services to be consumed and accessed by the activity.
[Webhook Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_webhook_activity.md>) | Using the webhook activity, call an endpoint, and pass a callback URL. The pipeline run waits for the callback to be invoked before proceeding to the next activity.
