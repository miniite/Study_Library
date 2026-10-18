---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_create_schedule_trigger/01_Azure_Data_Factory_and_Azure_Synap"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-schedule-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a trigger that runs a pipeline on a schedule - Azure Data Factory and Azure Synapse portal experience

[← overview](<_index.md>) · [Azure PowerShell →](<02_Azure_PowerShell.md>) · section 1/7 of [Create a trigger that runs a pipeline on a schedule](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to create a trigger in Azure Data Factory or Azure Synapse Analytics that runs a pipeline on a schedule.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-schedule-trigger](https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-schedule-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a schedule trigger to schedule a pipeline to run periodically, such as hourly or daily.

> **Note**
> For a complete walkthrough of creating a pipeline and a schedule trigger, which associates the trigger with the pipeline and runs and monitors the pipeline, see [Quickstart: Create a data factory by using Data Factory UI](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal).

1. Switch to the **Edit** tab in Data Factory or the **Integrate** tab in Azure Synapse.

    # [Azure Data Factory](#tab/data-factory)
    ![Screenshot that shows switching to the Edit tab.](<../../_media/switch_edit_tab_e7b453.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot that shows switching to the Integrate tab.](<../../_media/switch_edit_tab_synapse_a91f23.png>)

---

2. Select **Trigger** on the menu, and then select **New/Edit**.

    ![Screenshot that shows the New trigger menu.](<../../_media/new_trigger_menu_89d83c.png>)

1. On the **Add triggers** page, select **Choose trigger**, and then select **New**.

    ![Screenshot that shows the Add triggers pane.](<../../_media/add_trigger_new_button_0fcc40.png>)

1. On the **New trigger** page:

    1. Confirm that **Schedule** is selected for **Type**.
    1. Specify the start datetime of the trigger for **Start Date**. It's set to the current datetime in Coordinated Universal Time (UTC) by default.
    1. Specify the time zone in which the trigger is created. The time zone setting applies to **Start Date**, **End Date**, and **Schedule Execution Times** in **Advanced recurrence options**. Changing the **Time Zone** setting doesn't automatically change your start date. Make sure the start date is correct in the specified time zone. The **Scheduled Execution time of Trigger** is considered post the start date. (Ensure that the start date is at least 1 minute less than the execution time or else it triggers the pipeline in the next recurrence.)

        > **Note**
        > For time zones that observe daylight saving, trigger time auto-adjusts for the twice-a-year change, if the recurrence is set to **Days** or above. To opt out of the daylight saving change, select a time zone that doesn't observe daylight saving, for instance, UTC.
        >
        > Daylight saving adjustment only happens for a trigger with the recurrence set to **Days** or above. If the trigger is set to **Hours** or **Minutes** frequency, it continues to fire at regular intervals.

    1. Specify **Recurrence** for the trigger. Select one of the values from the dropdown list (**Every minute**, **Hourly**, **Daily**, **Weekly**, or **Monthly**). Enter the multiplier in the text box. For example, if you want the trigger to run once for every 15 minutes, you select **Every Minute** and enter **15** in the text box.
    1. Under **Recurrence**, if you choose **Day(s)**, **Week(s)**, or **Month(s)** from the dropdown list, you can see **Advanced recurrence options**.

       ![Screenshot that shows the advanced recurrence options of Day(s), Week(s), and Month(s).](<../../_media/advanced_baada1.png>)

    1. To specify an end-date time, select **Specify an end date**. Specify the **Ends On** information, and then select **OK**.

        A cost is associated with each pipeline run. If you're testing, you might want to ensure that the pipeline is triggered only a couple of times. However, ensure that there's enough time for the pipeline to run between the publish time and the end time. The trigger comes into effect only after you publish the solution, not when you save the trigger in the UI.

        ![Screenshot that shows the trigger settings.](<../../_media/trigger_settings_01_b97867.png>)

        ![Screenshot that shows trigger settings for the end date and time.](<../../_media/trigger_settings_02_64b857.png>)

1. In the **New Trigger** window, select **Yes** in the **Activated** option, and then select **OK**. You can use this checkbox to deactivate the trigger later.

    ![Screenshot that shows the Activated option.](<../../_media/trigger_settings_next_04add7.png>)

1. In the **New Trigger** window, review the warning message and then select **OK**.

    ![Screenshot that shows selecting the OK button.](<../../_media/new_trigger_finish_3a8a96.png>)

1. Select **Publish all** to publish the changes. Until you publish the changes, the trigger doesn't start triggering the pipeline runs.

    ![Screenshot that shows the Publish all button.](<../../_media/publish_2_aeb51f.png>)

1. Switch to the **Pipeline runs** tab on the left, and then select **Refresh** to refresh the list. You see the pipeline runs triggered by the scheduled trigger. Notice the values in the **Triggered By** column. If you use the **Trigger Now** option, you see the manual trigger run in the list.

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot that shows monitoring triggered runs in Data Factory.](<../../_media/monitor_triggered_runs_2a3c9e.png>)

    # [Azure Synapse](#tab/synapse-analytics)
    ![Screenshot that shows monitoring triggered runs in Synapse Analytics.](<../../_media/monitor_triggered_runs_synapse_c5ba8b.png>)

---

9. Switch to the **Trigger runs** > **Schedule** view.

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot that shows monitoring the schedule for trigger runs in Data Factory.](<../../_media/monitor_trigger_runs_1b0047.png>)

    # [Azure Synapse](#tab/synapse-analytics)
    ![Screenshot that shows monitoring the schedule for trigger runs in Synapse Analytics.](<../../_media/monitor_trigger_runs_synapse_223df4.png>)

---
