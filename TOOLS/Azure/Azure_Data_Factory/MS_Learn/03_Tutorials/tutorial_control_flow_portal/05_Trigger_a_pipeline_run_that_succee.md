---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_control_flow_portal/05_Trigger_a_pipeline_run_that_succee"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data and send email notifications on success and failure - Trigger a pipeline run that succeeds

[← Create a pipeline](<04_Create_a_pipeline.md>) · [Monitor the failed pipeline run →](<06_Monitor_the_failed_pipeline_run.md>) · section 5/6 of [Copy data and send email notifications on success and failure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to control flow of data in Azure Data Factory pipeline by using the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. To **trigger** a pipeline run, click **Trigger** on the toolbar, and click **Trigger Now**.

    ![Shows a screenshot of the Trigger Now button.](<../../_media/trigger_now_menu_a88e57.png>)
1. In the **Pipeline Run** window, do the following steps:

    1. Enter **adftutorial/adfv2branch/input** for the **sourceBlobContainer** parameter.
    1. Enter **adftutorial/adfv2branch/output** for the **sinkBlobContainer** parameter.
    1. Enter an **email address** of the **receiver**.
    1. Click **Finish**

        ![Pipeline run parameters](<../../_media/pipeline_run_parameters_bde7b0.png>)

## Monitor the successful pipeline run

1. To monitor the pipeline run, switch to the **Monitor** tab on the left. You see the pipeline run that was triggered manually by you. Use the **Refresh** button to refresh the list.

    ![Successful pipeline run](<../../_media/monitor_success_pipeline_run_8557a8.png>)
1. To **view activity runs** associated with this pipeline run, click the first link in the **Actions** column. You can switch back to the previous view by clicking **Pipelines** at the top. Use the **Refresh** button to refresh the list.

    ![Screenshot that shows how to view the list of activity runs.](<../../_media/activity_runs_success_b3ca5b.png>)

## Trigger a pipeline run that fails

1. Switch to the **Edit** tab on the left.
1. To **trigger** a pipeline run, click **Trigger** on the toolbar, and click **Trigger Now**.
1. In the **Pipeline Run** window, do the following steps:

    1. Enter **adftutorial/dummy/input** for the **sourceBlobContainer** parameter. Ensure that the dummy folder does not exist in the adftutorial container.
    1. Enter **adftutorial/dummy/output** for the **sinkBlobContainer** parameter.
    3. Enter an **email address** of the **receiver**.
    4. Click **Finish**.
