---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_schedule_azure_ssis_integration_runtim/08_Create_schedules_for_your_runbook"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and stop an Azure-SSIS integration runtime on a schedule - Create schedules for your runbook to start and stop an Azure-SSIS IR

[← Create and schedule an Azure Automation runbook that starts and stops an Azure-SSIS IR](<07_Create_and_schedule_an_Azure_Autom.md>) · [Related content →](<09_Related_content.md>) · section 8/9 of [Start and stop an Azure-SSIS integration runtime on a schedule](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - This article describes how to schedule starting and stopping an Azure-SSIS integration runtime by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the previous section, you created an Azure Automation runbook that can either start or stop an Azure-SSIS IR. In this section, you create two schedules for your runbook. When you're configuring the first schedule, you specify **START** for **OPERATION**. When you're configuring the second one, you specify **STOP** for **OPERATION**. For detailed steps to create schedules, see [Create a schedule](https://learn.microsoft.com/en-us/azure/data-factory/../automation/shared-resources/schedules#create-a-schedule).

1. On the **Runbook** page, select **Schedules**, and then select **+ Add a schedule** on the toolbar.

   ![Screenshot that shows the button for adding a schedule.](<../../_media/add_schedules_button_0f5042.png>)

2. On the **Schedule Runbook** pane, do the following actions:

    1. Select **Link a schedule to your runbook**.
    2. Select **Create a new schedule**.
    3. On the **New Schedule** pane, enter **Start IR daily** for **Name**.
    4. For **Starts**, enter a time that's a few minutes past the current time.
    5. For **Recurrence**, select **Recurring**.
    6. For **Recur every**, enter **1** and select **Day**.
    7. Select **Create**.

   ![Screenshot that shows selections for scheduling the start of an Azure-SSIS IR.](<../../_media/new_schedule_start_d56e26.png>)

3. Switch to the **Parameters and run settings** tab. Specify your resource group, data factory, and Azure-SSIS IR names. For **OPERATION**, enter **START**, and then select **OK**. Select **OK** again to see the schedule on the **Schedules** page of your runbook.

   ![Screenshot that highlights the value for the operation parameter in scheduling the start of a runbook.](<../../_media/start_schedule_b784bf.png>)

4. Repeat the previous two steps to create a schedule named **Stop IR daily**. Enter a time that's at least 30 minutes after the time that you specified for the **Start IR daily** schedule. For **OPERATION**, enter **STOP**, and then select **OK**. Select **OK** again to see the schedule on the **Schedules** page of your runbook.

5. On the **Runbook** page, select **Jobs** on the left menu. The page that opens lists the jobs created by your schedules at the specified times, along with their statuses. You can see the job details, such as its output, similar to what appeared after you tested your runbook.

   ![Screenshot that shows the schedule for starting an Azure-SSIS IR.](<../../_media/schedule_jobs_8293d3.png>)

6. When you finish testing, disable your schedules by editing them. Select **Schedules** on the left menu, select **Start IR daily/Stop IR daily**, and then select **No** for **Enabled**.
