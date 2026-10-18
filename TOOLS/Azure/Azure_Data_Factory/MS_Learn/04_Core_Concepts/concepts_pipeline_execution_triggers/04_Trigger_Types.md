---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_pipeline_execution_triggers/04_Trigger_Types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline execution and triggers in Azure Data Factory or Azure Synapse Analytics - Trigger Types

[← Manual execution with other APIs/SDKs](<03_Manual_execution_with_other_APIs_S.md>) · [Schedule trigger definition →](<05_Schedule_trigger_definition.md>) · section 4/9 of [Pipeline execution and triggers in Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - This article provides information about how to execute a pipeline in Azure Data Factory or Azure Synapse Analytics, either on-demand or by creating a trigger.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Triggers are another way that you can execute a pipeline run. Triggers represent a unit of processing that determines when a pipeline execution needs to be kicked off. Currently, the service supports three types of triggers:

- Schedule trigger: A trigger that invokes a pipeline on a wall-clock schedule.

- Tumbling window trigger: A trigger that operates on a periodic interval, while also retaining state.

- Event-based trigger: A trigger that responds to an event.

Pipelines and triggers have a many-to-many relationship (except for the tumbling window trigger). Multiple triggers can kick off a single pipeline, or a single trigger can kick off multiple pipelines. In the following trigger definition, the **pipelines** property refers to a list of pipelines that are triggered by the particular trigger. The property definition includes values for the pipeline parameters.
### Basic trigger definition

```json
{
    "properties": {
        "name": "MyTrigger",
        "type": "<type of trigger>",
        "typeProperties": {...},
        "pipelines": [
            {
                "pipelineReference": {
                    "type": "PipelineReference",
                    "referenceName": "<Name of your pipeline>"
                },
                "parameters": {
                    "<parameter 1 Name>": {
                        "type": "Expression",
                        "value": "<parameter 1 Value>"
                    },
                    "<parameter 2 Name>": "<parameter 2 Value>"
                }
            }
        ]
    }
}
```

## Schedule trigger

A schedule trigger runs pipelines on a wall-clock schedule. This trigger supports periodic and advanced calendar options. For example, the trigger supports intervals like "weekly" or "Monday at 5:00 PM and Thursday at 9:00 PM." The schedule trigger is flexible because the dataset pattern is agnostic, and the trigger doesn't discern between time-series and non-time-series data.

For more information about schedule triggers and, for examples, see [Create a trigger that runs a pipeline on a schedule](<../../06_Control_Flow_Parameters_and_Triggers/how_to_create_schedule_trigger/_index.md>).
