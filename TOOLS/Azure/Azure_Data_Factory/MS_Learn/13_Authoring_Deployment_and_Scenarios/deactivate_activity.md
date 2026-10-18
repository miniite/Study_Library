---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/deactivate_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/deactivate-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deactivate an Activity

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/deactivate-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to deactivate an activity to exclude from pipeline run and validation
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/deactivate-activity](https://learn.microsoft.com/en-us/azure/data-factory/deactivate-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

You can now deactivate one or more activities from a pipeline, and we skip them during validation and during pipeline run. This feature significantly improves pipeline developer efficiency, allowing customers to comment out part of the pipeline, without deleting it from the canvas. You may choose to reactivate them at a later time.

![Screenshot showing an inactive activity in pipeline](<../_media/deactivate_01_overview_a704ef.png>)

## Deactivate and Reactivate

There are two ways to deactivate an activity.

First, you may deactivate a single activity from its **General** tab. 

- Select the activity you want to deactivate
- Under **General** tab, select _Inactive_ for _Activity state_
- Pick a state for _Mark activity as_. Choose from _Succeeded_, _Failed_ or _Skipped_

![Deactivate one activity at a time](<../_media/deactivate_03_setup_single_a7daff.png>)

Alternatively, you can deactivate multiple activities with right click.

- Press down _Ctrl_ key to multi-select. Using your mouse, left click on all activities you want to deactivate
- Right click to bring up the drop down menu
- Select _Deactivate_ to deactivate them all
- To fine tune the settings for _Mark activity as_, go to **General** tab of the activity, and make appropriate changes

![Deactivate multiple activities all at once](<../_media/deactivate_04_setup_multiple_7e0d86.png>)

In both cases, you do need to deploy the changes to deactivate the parts during pipeline run.

To reactivate the activities, choose _Active_ for the _Activity State_, and they revert back to their previous behaviors, as expected.

## Behaviors

An inactive activity behaves differently in a pipeline. 

1. On canvas, the inactive activity is grayed out, with _Inactive sign_ placed next to the activity type
1. On canvas, a status sign (Succeeded, Failed or Skipped) is placed on the box, to visualize the _Mark activity as_ setting
1. The activity is excluded from pipeline validation. Hence, you don't need to provide all required fields for an inactive activity.
1. During debug run and pipeline run, the activity won't actually execute. Instead, it runs a place holder line item, with the reserved status **Inactive**
1. The branching option is controlled by _Mark activity as_ option. In other words:
    * if you mark the activity as _Succeeded_, the _UponSuccess_ or _UponCompletion_ branch runs
    * if you mark the activity as _Failed_, the _UponFailure_ or _UponCompletion_ branch runs
    * if you mark the activity as _Skipped_, the _UponSkip_ branch runs
    * for more information, please refer to [Conditional Execution](<../11_Monitoring_Troubleshooting_and_Cost/tutorial_pipeline_failure_error_handling/01_Conditional_paths.md#conditional-paths>)

![Screenshot showing activity run status of an inactive activity](<../_media/deactivate_02_run_status_87e9f0.png>)

## Best practices

Deactivation is a powerful tool for pipeline developer. It allows developers to "comment out" part of the code, without permanently deleting the activities. It shines in following scenarios:

- When developing a pipeline, developer can add place holder inactive activities before filling all the required fields. For instance, I need a Copy activity from SQL Server to Data warehouse, but I haven't set up all the connections yet. So I use an _inactive_ copy activity as the place holder for iterative development process.
- After deployment, developer can comment out certain activities that are constantly causing troubles to avoid costly retries. For instance, my on-premises SQL server is having network connection issues, and I know my copy activities fail for certain. I may want to deactivate the copy activity, to avoid retry requests from flooding the brittle system.

### Known limitations

An inactive activity never actually runs. This means the activity won't have an error field, or its typical output fields. Any references to missing fields may throw errors downstream.

## Related content

Learn more about Azure Data Factory and Synapse pipelines.

-   [Conditional Execution](<../11_Monitoring_Troubleshooting_and_Cost/tutorial_pipeline_failure_error_handling/_index.md>)
