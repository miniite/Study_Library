---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_schedule_azure_ssis_integration_runtim/05_Prerequisites_Create_and_schedule"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and stop an Azure-SSIS integration runtime on a schedule - Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Monitor your pipelines and triggers in the Azure portal

[← Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Schedule your pipelines](<04_Prerequisites_Create_and_schedule.md>) · [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Monitor your pipelines and triggers by using PowerShell →](<06_Prerequisites_Create_and_schedule.md>) · section 5/9 of [Start and stop an Azure-SSIS integration runtime on a schedule](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - This article describes how to schedule starting and stopping an Azure-SSIS integration runtime by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- To monitor trigger runs and pipeline runs, use the **Monitor** tab on the left side of the Data Factory UI or app. For detailed steps, see [Visually monitor Azure Data Factory](<../../11_Monitoring_Troubleshooting_and_Cost/monitor_visually/_index.md>).

   ![Screenshot that shows the pane for monitoring pipeline runs.](<../../_media/pipeline_runs_bb2ddb.png>)

- To view the activity runs associated with a pipeline run, select the first link (**View Activity Runs**) in the **Actions** column. For the third pipeline, three activity runs appear: one for each chained activity in the pipeline (web activity to start your IR, Execute SSIS Package activity to run your package, and web activity to stop your IR). To view the pipeline runs again, select the **Pipelines** link at the top.

   ![Screenshot that shows activity runs.](<../../_media/activity_runs_1ba130.png>)

- To view the trigger runs, select **Trigger Runs** from the dropdown list under **Pipeline Runs** at the top.

   ![Screenshot that shows trigger runs.](<../../_media/trigger_runs_9bcefc.png>)
