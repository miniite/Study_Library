---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_system_variables"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-system-variables"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# System variables supported by Azure Data Factory and Azure Synapse Analytics

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-system-variables)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes system variables supported by Azure Data Factory and Azure Synapse Analytics. You can use these variables in expressions when defining entities within either service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-system-variables](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-system-variables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article describes system variables supported by Azure Data Factory and Azure Synapse. You can use these variables in expressions when defining entities within either service.

## Pipeline scope

These system variables can be referenced anywhere in the pipeline JSON.

| Variable Name | Description |
| --- | --- |
| @pipeline().DataFactory |Name of the data  or Synapse workspace the pipeline run is running in |
| @pipeline().Pipeline |Name of the pipeline |
| @pipeline().RunId |ID of the specific pipeline run |
| @pipeline().TriggerType |The type of trigger that invoked the pipeline (for example, `ScheduleTrigger`, `BlobEventsTrigger`). For a list of supported trigger types, see [Pipeline execution and triggers](<../04_Core_Concepts/concepts_pipeline_execution_triggers/_index.md>). A trigger type of `Manual` indicates that the pipeline was triggered manually. |
| @pipeline().TriggerId|ID of the trigger that invoked the pipeline |
| @pipeline().TriggerName|Name of the trigger that invoked the pipeline |
| @pipeline().TriggerTime|Time of the trigger run that invoked the pipeline. This is the time at which the trigger **actually** fired to invoke the pipeline run, and it could differ slightly from the trigger's scheduled time.  |
| @pipeline().GroupId | ID of the group to which pipeline run belongs. |
| @pipeline()?.TriggeredByPipelineName | Name of the pipeline that triggers the pipeline run. Applicable when the pipeline run is triggered by an ExecutePipeline activity. Evaluate to _Null_ when used in other circumstances. Note the question mark after @pipeline() |
| @pipeline()?.TriggeredByPipelineRunId | Run ID of the pipeline that triggers the pipeline run. Applicable when the pipeline run is triggered by an ExecutePipeline activity. Evaluate to _Null_ when used in other circumstances. Note the question mark after @pipeline() |

>**Note**
>Trigger-related date/time system variables (in both pipeline and trigger scopes) return UTC dates in ISO 8601 format, for example, `2017-06-01T22:20:00.4061448Z`.

## Schedule trigger scope

These system variables can be referenced anywhere in the trigger JSON for triggers of type [ScheduleTrigger](<../04_Core_Concepts/concepts_pipeline_execution_triggers/04_Trigger_Types.md#schedule-trigger>).

| Variable Name | Description |
| --- | --- |
| @trigger().scheduledTime |Time at which the trigger was scheduled to invoke the pipeline run. |
| @trigger().startTime |Time at which the trigger **actually** fired to invoke the pipeline run. This might differ slightly from the trigger's scheduled time. |

## Tumbling window trigger scope

These system variables can be referenced anywhere in the trigger JSON for triggers of type [TumblingWindowTrigger](<../04_Core_Concepts/concepts_pipeline_execution_triggers/06_Tumbling_window_trigger.md#tumbling-window-trigger>).

| Variable Name | Description |
| --- | --- |
| @trigger().outputs.windowStartTime |Start of the window associated with the trigger run. |
| @trigger().outputs.windowEndTime |End of the window associated with the trigger run. |
| @trigger().scheduledTime |Time at which the trigger was scheduled to invoke the pipeline run. |
| @trigger().startTime |Time at which the trigger **actually** fired to invoke the pipeline run. This might differ slightly from the trigger's scheduled time. |

## Storage event trigger scope

These system variables can be referenced anywhere in the trigger JSON for triggers of type [BlobEventsTrigger](<../04_Core_Concepts/concepts_pipeline_execution_triggers/08_Event_based_trigger.md#event-based-trigger>).

| Variable Name | Description |
| --- | --- |
| @triggerBody().fileName  |Name of the file whose creation or deletion caused the trigger to fire.   |
| @triggerBody().folderPath  |Path to the folder that contains the file specified by `@triggerBody().fileName`. The first segment of the folder path is the name of the Azure Blob Storage container.  |
| @trigger().startTime |Time at which the trigger fired to invoke the pipeline run. |

> **Note**
> If you're creating your pipeline and trigger in [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is), you must use `@trigger().outputs.body.fileName` and `@trigger().outputs.body.folderPath` as parameters. Those two properties capture blob information. Use those properties instead of using `@triggerBody().fileName` and `@triggerBody().folderPath`.

## Custom event trigger scope

These system variables can be referenced anywhere in the trigger JSON for triggers of type [CustomEventsTrigger](<../04_Core_Concepts/concepts_pipeline_execution_triggers/08_Event_based_trigger.md#event-based-trigger>).

>**Note**
>The service expects custom events to be formatted with [Azure Event Grid event schema](https://learn.microsoft.com/en-us/azure/data-factory/../event-grid/event-schema).

| Variable Name | Description
| --- | --- |
| @triggerBody().event.eventType | Type of events that triggered the Custom Event Trigger run. Event type is customer-defined field and take on any values of string type. |
| @triggerBody().event.subject | Subject of the custom event that caused the trigger to fire. |
| @triggerBody().event.data._keyName_ | Data field in custom event is a free from JSON blob, which customer can use to send messages and data. Use data._keyName_ to reference each field. For example, @triggerBody().event.data.callback returns the value for the _callback_ field stored under _data_. |
| @trigger().startTime | Time at which the trigger fired to invoke the pipeline run. |

> **Note**
> If you're creating your pipeline and trigger in [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is), you must use `@trigger().outputs.body.event` as parameters. This property captures event information. Use this property instead of using `@triggerBody().event`.

## Related content

* For information about how these variables are used in expressions, see [Expression language & functions](<control_flow_expression_language_functions/_index.md>).
* To use trigger scope system variables in pipeline, see [Reference trigger metadata in pipeline](<how_to_use_trigger_parameterization.md>)
