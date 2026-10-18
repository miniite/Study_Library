---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_copy_data_portal/05_Trigger_the_pipeline_on_a_schedule"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Copy data from Azure Blob storage to a database in Azure SQL Database by using Azure Data Factory - Trigger the pipeline on a schedule

[← Trigger the pipeline manually](<04_Trigger_the_pipeline_manually.md>) · [Related content →](<06_Related_content.md>) · section 5/6 of [Tutorial: Copy data from Azure Blob storage to a database in Azure SQL Database by using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - This tutorial provides instructions to create a data factory with a pipeline with a copy activity to copy data from Azure Blob storage to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this schedule, you create a schedule trigger for the pipeline. The trigger runs the pipeline on the specified schedule, such as hourly or daily. Here you set the trigger to run every minute until the specified end datetime.

1. Go to the **Author** tab on the left above the monitor tab.

1. Go to your pipeline, select **Trigger** on the tool bar, and select **New/Edit**.

1. In the **Add triggers** dialog box, select **Choose trigger** and select **+ New**.

1. In the **New Trigger** window, take the following steps:

    a. Under **Name**, enter **RunEveryMinute**.

    b. Update the **Start date** for your trigger. If the date is before current datetime, the trigger will start to take effect once the change is published. 

    c. Under **Time zone**, select the drop-down list.

    d. Set the **Recurrence** to **Every 1 Minute(s)**.

    e. Select the checkbox for **Specify an end date**, and update the **End On** part to be a few minutes past the current datetime. The trigger is activated only after you publish the changes. If you set it to only a couple of minutes apart, and you don't publish it by then, you don't see a trigger run.

    f. For **Activated** option, select **Yes**.

    g. Select **OK**.

    > **Important**
    > A cost is associated with each pipeline run, so set the end date appropriately.

1. On the **Edit trigger** page, review the warning, and then select **Save**. The pipeline in this example doesn't take any parameters.

1. Select **Publish all** to publish the change.

1. Go to the **Monitor** tab on the left to see the triggered pipeline runs.

    ![Triggered pipeline runs](<../../_media/triggered_pipeline_runs_inline_and_expen_f0022f.png>)

1. To switch from the **Pipeline Runs** view to the **Trigger Runs** view, select **Trigger Runs** on the left side of the window.

1. You see the trigger runs in a list.

1. Verify that two rows per minute (for each pipeline run) are inserted into the **emp** table until the specified end time.

## Disable trigger

To disable your every minute trigger that you created, follow these steps:

1. Select the **Manage** pane on the left side.

1. Under **Author** select **Triggers**.

1. Hover over the **RunEveryMinute** trigger you created.
    1. Select the **Stop** button to disable the trigger from running.
    1. Select the **Delete** button to disable and delete the trigger.

1. Select **Publish all** to save your changes.
