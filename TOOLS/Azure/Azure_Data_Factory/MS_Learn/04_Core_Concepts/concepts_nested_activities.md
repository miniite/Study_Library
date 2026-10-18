---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_nested_activities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-nested-activities"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Nested activities in Azure Data Factory and Azure Synapse Analytics

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/concepts-nested-activities)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about nested activities in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-nested-activities](https://learn.microsoft.com/en-us/azure/data-factory/concepts-nested-activities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article helps you understand nested activities in Azure Data Factory and Azure Synapse Analytics and how to use them, limitations, and best practices.

## Overview

A Data Factory or Synapse Workspace pipeline can contain control flow activities that allow for other activities to be contained inside of them. Think of these nested activities as containers that hold one or more other activities that can execute depending on the top level control flow activity.

See the following example with an If activity that has one activity contained.

![Screenshot showing an example If Condition activity with a contained activity inside.](<../_media/nested_activity_example_7ca390.png>)

## Control flow activities

The following control flow activities support nested activities:

Control activity | Description
---------------- | -----------
[For Each](<../06_Control_Flow_Parameters_and_Triggers/control_flow_for_each_activity/_index.md>) | ForEach Activity defines a repeating control flow in your pipeline. This activity is used to iterate over a collection and executes specified activities in a loop. The loop implementation of this activity is similar to the Foreach looping structure in programming languages.
[If Condition Activity](<../06_Control_Flow_Parameters_and_Triggers/control_flow_if_condition_activity/_index.md>) | The If Condition can be used to branch based on condition that evaluates to true or false. The If Condition activity provides the same functionality that an if statement provides in programming languages. It evaluates a set of activities when the condition evaluates to `true` and another set of activities when the condition evaluates to `false.`
[Until Activity](<../06_Control_Flow_Parameters_and_Triggers/control_flow_until_activity/_index.md>) | Implements Do-Until loop that is similar to Do-Until looping structure in programming languages. It executes a set of activities in a loop until the condition associated with the activity evaluates to true. You can specify a time-out value for the until activity.
[Switch Activity](<../06_Control_Flow_Parameters_and_Triggers/control_flow_switch_activity/_index.md>) | The Switch activity provides the same functionality that a switch statement provides in programming languages. It evaluates a set of activities corresponding to a case that matches the condition evaluation.

## Navigating nested activities

There are two primary ways to navigate to the contained activities in a nested activity.

1. Each control flow activity that supports nested activities has an activity tab. Selecting the activity tab will then give you a pencil icon you can select to drill down into the inner activities panel. 
![Screenshot showing an example If Condition activity with a highlight on the pencil icon to navigate.](<../_media/nested_activity_navigation_2b092c.png>)

2. From the activity on the pipeline canvas, you can select the pencil icon to drill down into the inner activities panel. Additionally, the ForEach and Until activities support double-clicking on the activity to drill down to the inner activities panel.
![Screenshot showing an example If Condition activity on the pipeline canvas highlighting the pencil icon.](<../_media/nested_activity_canvas_navigation_837c8f.png>)

Your pipeline canvas will then switch to the context of the inner activity container that you selected. There will also be a breadcrumb trail at the top you can select to navigate back to the parent pipeline.
![Screenshot showing an example If Condition activity inside the true branch with a highlight on the breadcrumb to navigate back to the parent pipeline.](<../_media/nested_activity_breadcrumb_0f462f.png>)

## Nested activity embedding limitations

There are constraints on the activities that support nesting (ForEach, Until, Switch, and If Condition), for nesting another nested activity. Specifically:

- If and Switch can be used inside ForEach or Until activities.
- If and Switch can't be used inside If and Switch activities.
- ForEach or Until support only a single level of nesting.

See the best practices section below on how to use other pipeline activities to enable this scenario. In addition, the 
[Validation Activity](<../06_Control_Flow_Parameters_and_Triggers/control_flow_validation_activity.md>) can't be placed inside of a nested activity.

If and Switch can be used inside ForEach or Until activities.
ForEach or Until supports only single level nesting
If and Switch can't be used inside If and Switch activities.

## Best practices for multiple levels of nested activities

In order to have logic that supports nesting more than one level deep, you can use the [Execute Pipeline Activity](<../06_Control_Flow_Parameters_and_Triggers/control_flow_execute_pipeline_activity.md>) inside of your nested activity to call another pipeline that then can have another level of nested activities. A common use case for this pattern is with the ForEach loop where you need to additionally loop based off logic in the inner activities. 

An example of this pattern would be if you had a file system that had a list of folders and each folder there are multiple files you want to process. You would accomplish this pattern, generally, by performing the following.
1. Using a [Get Metadata Activity](<../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>) first to get a list of just the folders.
2. Pass the result of the Get Metadata activity into the Items list of a ForEach activity. Each iteration then represents a single folder to process.
3. In the inner activities panel of the ForEach activity, use another Get Metadata activity to get a list of files inside of the folder.
4. Call an Execute Pipeline activity that has an array parameter and pass it an array of those filenames.
5. In the child pipeline, you could then use another nested activity (such as ForEach) with the passed in array list to iterate over the files and perform one or more sets of inner activities.
 
The parent pipeline would look similar to the below example.

[ ![Screenshot showing an example parent pipeline calling a child pipeline in a ForEach loop.](<../_media/nested_activity_execute_pipeline_9946b5.png>) ](media/concepts-pipelines-activities/nested-activity-execute-pipeline.png#lightbox)

The child pipeline would look similar to the below example.

 ![Screenshot showing an example child pipeline with a ForEach loop.](<../_media/nested_activity_execute_child_pipeline_843ea5.png>)

## Related content

See the following tutorials for step-by-step instructions for creating pipelines and datasets.

- [Tutorial: Copy multiple tables in bulk by using Azure Data Factory in the Azure portal](<../03_Tutorials/tutorial_bulk_copy_portal/_index.md>)
- [Tutorial: Incrementally load data from a source data store to a destination data store](<../03_Tutorials/tutorial_incremental_copy_overview.md>)
