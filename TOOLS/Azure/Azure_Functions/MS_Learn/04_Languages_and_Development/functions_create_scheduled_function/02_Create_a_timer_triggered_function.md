---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_create_scheduled_function/02_Create_a_timer_triggered_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-scheduled-function"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a function in the Azure portal that runs on a schedule - Create a timer triggered function

[← Prerequisites + Create a function app](<01_Prerequisites_Create_a_function_ap.md>) · [Clean up resources →](<03_Clean_up_resources.md>) · section 2/3 of [Create a function in the Azure portal that runs on a schedule](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use the Azure portal to create a function that runs based on a schedule that you define.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-scheduled-function](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-scheduled-function); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In your function app, select **Overview**, and then select **+ Create** under **Functions**.

   ![Screenshot of adding a function in the Azure portal.](<../../_media/function_create_function_6f6cf7.png>)

1. Under **Select a template**, scroll down and choose the **Timer trigger** template.

    ![Screenshot of select the timer trigger page in the Azure portal.](<../../_media/function_select_timer_trigger_template_ed086e.png>)

1. In **Template details**, configure the new trigger with the settings as specified in the table below the image, and then select **Create**.

    ![Screenshot that shows the New Function page with the Timer Trigger template selected.](<../../_media/function_configure_timer_trigger_new_b3006f.png>)

    | Setting | Suggested value | Description |
    |---|---|---|
    | **Name** | Default | Defines the name of your timer triggered function. |
    | **Schedule** | 0 \*/1 \* \* \* \* | A six field [CRON expression](<../../05_Triggers_and_Bindings/functions_bindings_timer/05_Usage.md#ncrontab-expressions>) that schedules your function to run every minute. |

## Test the function

1. In your function, select **Code + Test** and expand the **Logs**.

    ![Screenshot of the Test the timer trigger page in the Azure portal.](<../../_media/function_code_test_timer_trigger_e84914.png>)

1. Verify execution by viewing the information written to the logs.

    ![Screenshot showing the View the timer trigger page in the Azure portal.](<../../_media/function_timer_logs_view_ef5290.png>)

Now, you change the function's schedule so that it runs once every hour instead of every minute.

## Update the timer schedule

1. In your function, select **Integration**. Here, you define the input and output bindings for your function and also set the schedule.

1. Select **Timer (myTimer)**.

    ![Screenshot of Update the timer schedule page in the Azure portal.](<../../_media/function_update_timer_schedule_new_ed9300.png>)

1. Update the **Schedule** value to `0 0 */1 * * *`, and then select **Save**.  

    ![Screenshot of the Update function timer schedule page in the Azure portal.](<../../_media/function_edit_timer_schedule_c1cc27.png>)

You now have a function that runs once every hour, on the hour.
