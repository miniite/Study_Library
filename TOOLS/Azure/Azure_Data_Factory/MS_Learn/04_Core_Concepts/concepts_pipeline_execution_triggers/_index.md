---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_pipeline_execution_triggers"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline execution and triggers in Azure Data Factory or Azure Synapse Analytics

**Learn page, split into 9 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers)

<!-- explainer:start -->
> **From Microsoft Learn** - This article provides information about how to execute a pipeline in Azure Data Factory or Azure Synapse Analytics, either on-demand or by creating a trigger.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

A _pipeline run_ in Azure Data Factory and Azure Synapse defines an instance of a pipeline execution. For example, say you have a pipeline that executes at 8:00 AM, 9:00 AM, and 10:00 AM. In this case, there are three separate runs of the pipeline or pipeline runs. Each pipeline run has a unique pipeline run ID. A run ID is a GUID that uniquely defines that particular pipeline run.

Pipeline runs are typically instantiated by passing arguments to parameters that you define in the pipeline. You can execute a pipeline either manually or by using a _trigger_. This article provides details about both ways of executing a pipeline.

## Sections (read in order)

1. [Create triggers with UI](<01_Create_triggers_with_UI.md>)
2. [Manual execution](<02_Manual_execution.md>)
3. [Manual execution with other APIs/SDKs](<03_Manual_execution_with_other_APIs_S.md>)
4. [Trigger Types](<04_Trigger_Types.md>)
5. [Schedule trigger definition](<05_Schedule_trigger_definition.md>)
6. [Tumbling window trigger](<06_Tumbling_window_trigger.md>)
7. [Examples of trigger recurrence schedules](<07_Examples_of_trigger_recurrence_sch.md>)
8. [Event-based trigger](<08_Event_based_trigger.md>)
9. [Trigger type comparison](<09_Trigger_type_comparison.md>)
