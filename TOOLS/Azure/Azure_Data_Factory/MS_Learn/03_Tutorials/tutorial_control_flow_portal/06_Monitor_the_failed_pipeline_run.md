---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_control_flow_portal/06_Monitor_the_failed_pipeline_run"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data and send email notifications on success and failure - Monitor the failed pipeline run

[← Trigger a pipeline run that succeeds](<05_Trigger_a_pipeline_run_that_succee.md>) · [overview ↑](<_index.md>) · section 6/6 of [Copy data and send email notifications on success and failure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to control flow of data in Azure Data Factory pipeline by using the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. To monitor the pipeline run, switch to the **Monitor** tab on the left. You see the pipeline run that was triggered manually by you. Use the **Refresh** button to refresh the list.

    ![Failure pipeline run](<../../_media/monitor_failure_pipeline_run_73be66.png>)
1. Click **Error** link for the pipeline run to see details about the error.

    ![Pipeline error](<../../_media/pipeline_error_message_826dfe.png>)
1. To **view activity runs** associated with this pipeline run, click the first link in the **Actions** column. Use the **Refresh** button to refresh the list. Notice that the Copy activity in the pipeline failed. The Web activity succeeded to send the failure email to the specified receiver.

    ![Activity runs](<../../_media/activity_runs_failure_199957.png>)
1. Click **Error** link in the **Actions** column to see details about the error.

    ![Activity run error](<../../_media/activity_run_error_ed46e1.png>)

## Related content

You performed the following steps in this tutorial:

> [!div class="checklist"]
> * Create a data factory.
> * Create an Azure Storage linked service.
> * Create an Azure Blob dataset
> * Create a pipeline that contains a copy activity and a web activity
> * Send outputs of activities to subsequent activities
> * Utilize parameter passing and system variables
> * Start a pipeline run
> * Monitor the pipeline and activity runs

You can now proceed to the Concepts section for more information about Azure Data Factory.
> [!div class="nextstepaction"]
>[Pipelines and activities](<../../04_Core_Concepts/concepts_pipelines_activities/_index.md>)
