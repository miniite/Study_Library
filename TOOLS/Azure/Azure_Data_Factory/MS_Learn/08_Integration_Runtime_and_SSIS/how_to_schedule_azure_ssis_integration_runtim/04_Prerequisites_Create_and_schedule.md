---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_schedule_azure_ssis_integration_runtim/04_Prerequisites_Create_and_schedule"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and stop an Azure-SSIS integration runtime on a schedule - Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Schedule your pipelines

[← Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Test run your pipelines](<03_Prerequisites_Create_and_schedule.md>) · [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Monitor your pipelines and triggers in the Azure portal →](<05_Prerequisites_Create_and_schedule.md>) · section 4/9 of [Start and stop an Azure-SSIS integration runtime on a schedule](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - This article describes how to schedule starting and stopping an Azure-SSIS integration runtime by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now that your pipelines work as you expected, you can create triggers to run them at specified cadences. For details about associating triggers with pipelines, see [Configure schedules for pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/scheduled-triggers).

1. On the pipeline toolbar, select **Trigger**, and then select **New/Edit**.

   ![Screenshot that shows the menu option for creating or editing a trigger.](<../../_media/trigger_new_menu_f153d8.png>)

2. On the **Add Triggers** pane, select **+ New**.

   ![Screenshot that shows the pane for adding a trigger.](<../../_media/add_triggers_new_7cc5a1.png>)

3. On the **New Trigger** pane, do the following actions:

    1. For **Name**, enter a name for the trigger. In the following example, **trigger2** is the trigger name.
    2. For **Type**, select **Schedule**.
    3. For **Start date**, enter a start date and time in UTC.
    4. For **Recurrence**, enter a cadence for the trigger. In the following example, it's once every day.
    5. If you want the trigger to have an end date, select **Specify an end date**, and then select a date and time.
    6. Select **Start trigger on creation** to activate the trigger immediately after you publish all the Data Factory settings.
    7. Select **OK**.

   ![Screenshot that shows the pane for creating a new trigger.](<../../_media/new_trigger_window_4cea2b.png>)

4. On the **Trigger Run Parameters** page, review any warnings, and then select **Finish**.
5. Publish all the Data Factory settings by selecting **Publish all** on the factory toolbar.

   ![Screenshot that shows the button for publishing all Data Factory settings.](<../../_media/publish_all_button_8a6e6d.png>)
