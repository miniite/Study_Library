---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_for_each_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-for-each-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ForEach activity in Azure Data Factory and Azure Synapse Analytics

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-for-each-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - The For Each Activity defines a repeating control flow in an Azure Data Factory or Azure Synapse Analytics pipeline. The For Each Activity is used for iterating over a collection to execute actions on each item in the collection individually.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-for-each-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-for-each-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [ForEach activity](https://learn.microsoft.com/en-us/fabric/data-factory/foreach-activity).

The ForEach Activity defines a repeating control flow in an Azure Data Factory or Synapse pipeline. This activity is used to iterate over a collection and executes specified activities in a loop. The loop implementation of this activity is similar to Foreach looping structure in programming languages.

## Sections (read in order)

1. [Create a ForEach activity with UI](<01_Create_a_ForEach_activity_with_UI.md>)
2. [Syntax](<02_Syntax.md>)
3. [Type properties](<03_Type_properties.md>)
4. [Iterating over a single activity](<04_Iterating_over_a_single_activity.md>)
5. [Iterate over multiple activities](<05_Iterate_over_multiple_activities.md>)
6. [Limitations and workarounds](<06_Limitations_and_workarounds.md>)
