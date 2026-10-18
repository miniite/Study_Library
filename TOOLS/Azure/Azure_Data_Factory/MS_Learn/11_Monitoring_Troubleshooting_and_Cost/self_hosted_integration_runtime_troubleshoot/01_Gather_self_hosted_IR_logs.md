---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/01_Gather_self_hosted_IR_logs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Gather self-hosted IR logs

[← overview](<_index.md>) · [Self-hosted IR general failure or error - Out of memory issue →](<02_Self_hosted_IR_general_failure_or.md>) · section 1/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Azure Data Factory and Azure Synapse Analytics

For failed activities that are running on a self-hosted IR or a shared IR, the service supports viewing and uploading error logs. To get the error report ID, follow the instructions here, and then enter the report ID to search for related known issues.

1. On the Monitor page for the service UI, select **Pipeline runs**.

1. Under **Activity runs**, in the **Error** column, select the highlighted button to display the activity logs, as shown in the following screenshot:

    # [Azure Data Factory](#tab/data-factory)
    
    ![Screenshot of the &quot;Activity runs&quot; section on the &quot;All pipeline runs&quot; pane.](<../../_media/activity_runs_page_7576b0.png>)
    
    # [Azure Synapse](#tab/synapse-analytics)
    
    ![Screenshot of the &quot;Activity runs&quot; section on the &quot;All pipeline runs&quot; pane.](<../../_media/activity_runs_page_synapse_eb6f57.png>)
    
    ---
    
    The activity logs are displayed for the failed activity run.
    
    ![Screenshot of the activity logs for the failed activity.](<../../_media/send_logs_b87c8e.png>) 
    
1. For further assistance, select **Send logs**.
 
   The **Share the self-hosted integration runtime (IR) logs with Microsoft** window opens.

    ![Screenshot of the &quot;Share the self-hosted integration runtime (IR) logs with Microsoft&quot; window.](<../../_media/choose_logs_5b6956.png>)

1. Select which logs you want to send. 
    * For a *self-hosted IR*, you can upload logs that are related to the failed activity or all logs on the self-hosted IR node. 
    * For a *shared IR*, you can upload only logs that are related to the failed activity.

1. When the logs are uploaded, keep a record of the Report ID for later use if you need further assistance to solve the issue.

    ![Screenshot of the displayed report ID in the upload progress window for the IR logs.](<../../_media/upload_logs_aeedb7.png>)

> **Note**
> Log viewing and uploading requests are executed on all online self-hosted IR instances. If any logs are missing, make sure that all the self-hosted IR instances are online. 

### Microsoft Purview

For failed Microsoft Purview activities that are running on a self-hosted IR or shared IR, the service supports viewing and uploading error logs from the [Windows Event Viewer](https://learn.microsoft.com/en-us/shows/inside/event-viewer).

You can look up any errors you see in the error guide below.
To get support and troubleshooting guidance for self-hosted integration runtime (SHIR) issues, you might need to generate an error report ID and [contact Microsoft support](https://azure.microsoft.com/support/create-ticket/).

To generate the error report ID for Microsoft Support, follow these instructions:

1. Before starting a scan in the Microsoft Purview governance portal:

    1. Navigate to the machine where the self-hosted integration runtime is installed and open the Windows Event Viewer.
    1. Clear the Windows Event Viewer logs in the **Integration Runtime** section. Right-click on the logs and select the clear logs option.
    1. Navigate back to the Microsoft Purview governance portal and start the scan.

1. Once the scan shows status **Failed**, navigate back to the SHIR VM, or machine and refresh the event viewer in the **Integration Runtime** section.
1. The activity logs are displayed for the failed scan run.

1. For further assistance from Microsoft, select **Send Logs**.

   The **Share the self-hosted integration runtime (SHIR) logs with Microsoft** window opens.

    ![Screenshot of the send logs button on the self-hosted integration runtime (SHIR) to upload logs to Microsoft.](<../../_media/send_logs_integration_runtime_40c20f.png>)

1. Select which logs you want to send.

    * For a *self-hosted IR*, you can upload logs that are related to the failed activity or all logs on the self-hosted IR node.
    * For a *shared IR*, you can upload only logs that are related to the failed activity.

1. When the logs are uploaded, keep a record of the Report ID for later use if you need further assistance to solve the issue.

    ![Screenshot of the displayed report ID in the upload progress window for the Purview SHIR logs.](<../../_media/send_logs_complete_499dae.png>)

> **Note**
> Log viewing and uploading requests are executed on all online self-hosted IR instances. If any logs are missing, make sure that all the self-hosted IR instances are online.
