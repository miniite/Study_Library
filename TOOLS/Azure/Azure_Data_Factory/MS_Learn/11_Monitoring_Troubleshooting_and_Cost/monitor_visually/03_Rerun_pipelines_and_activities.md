---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/monitor_visually/03_Rerun_pipelines_and_activities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Visually monitor Azure Data Factory - Rerun pipelines and activities

[← Monitor activity runs](<02_Monitor_activity_runs.md>) · [Monitor consumption →](<04_Monitor_consumption.md>) · section 3/5 of [Visually monitor Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to visually monitor Azure data factories
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually](https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Rerun behavior of the container activities is as follows:
 
- `Wait`- Activity will behave as before.
- `Set Variable` - Activity will behave as before.
- `Filter` - Activity will behave as before.
- `Until` Activity will evaluate the expression and will loop until the condition is satisfied. Inner activities may still be skipped based on the rerun rules.
- `Foreach` Activity will always loop on the items it receives. Inner activities may still be skipped based on the rerun rules.
- `If and switch` - Conditions will always be evaluated. All inner activities will be evaluated. Inner activities may still be skipped based on the rerun rules, but activities such as Execute Pipeline will rerun.
- `Execute pipeline activity` - The child pipeline will be triggered, but all activities in the child pipeline may still be skipped based on the rerun rules.

To rerun a pipeline that has previously ran from the start, hover over the specific pipeline run and select **Rerun**. If you select multiple pipelines, you can use the **Rerun** button to run them all.

![Screenshot of rerun a pipeline.](<../../_media/rerun_pipeline_672d5b.png>)

If you wish to rerun starting at a specific point, you can do so from the activity runs view. Select the activity you wish to start from and select **Rerun from activity**. 

![Screenshot of rerun an activity run.](<../../_media/rerun_activity_dcc58b.png>)

You can also rerun a pipeline and change the parameters. Select the **New parameters** button to change the parameters.

![Screenshot of rerun an activity run with new parameters.](<../../_media/monitor_rerun_new_parameters_05dd67.png>)

> **Note**
> Rerunning a pipeline with new parameters will be considered a new pipeline run so will not show under the rerun groupings for a pipeline run.

### Rerun from failed activity

If an activity fails, times out, or is canceled, you can rerun the pipeline from that failed activity by selecting **Rerun from failed activity**.

![Screenshot of rerun failed activity.](<../../_media/rerun_failed_activity_2c8bf4.png>)

### View rerun history

You can view the rerun history for all the pipeline runs in the list view.

![Screenshot of view history.](<../../_media/rerun_history_1_8a53da.png>)

You can also view rerun history for a particular pipeline run.

![Screenshot of view history for a pipeline run.](<../../_media/view_rerun_history_61ed10.png>)
