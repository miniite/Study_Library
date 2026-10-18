---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/monitor_visually/02_Monitor_activity_runs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Visually monitor Azure Data Factory - Monitor activity runs

[← Monitor pipeline runs](<01_Monitor_pipeline_runs.md>) · [Rerun pipelines and activities →](<03_Rerun_pipelines_and_activities.md>) · section 2/5 of [Visually monitor Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to visually monitor Azure data factories
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually](https://learn.microsoft.com/en-us/azure/data-factory/monitor-visually); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To get a detailed view of the individual activity runs of a specific pipeline run, click on the pipeline name.

![Screenshot of view activity runs.](<../../_media/view_activity_runs_fd6759.png>)

The list view shows activity runs that correspond to each pipeline run. Hover over the specific activity run to get run-specific information such as the JSON input, JSON output, and detailed activity-specific monitoring experiences.

![Screenshot of information about SalesAnalyticsMLPipeline, followed by a list of activity runs.](<../../_media/activity_runs_08a257.png>)

| **Column name** | **Description** |
| --- | --- |
| Activity Name | Name of the activity inside the pipeline |
| Activity Type | Type of the activity, such as **Copy**, **ExecuteDataFlow**, or **AzureMLExecutePipeline** |
| Actions | Icons that allow you to see JSON input information, JSON output information, or detailed activity-specific monitoring experiences | 
| Run Start | Start date and time for the activity run (MM/DD/YYYY, HH:MM:SS AM/PM) |
| Duration | Run duration (HH:MM:SS) |
| Status | **Failed**, **Succeeded**, **In Progress**, or **Canceled** |
| Integration Runtime | Which Integration Runtime the activity was run on |
| User Properties | User-defined properties of the activity |
| Error | If the activity failed, the run error |
| Run ID | ID of the activity run |

If an activity failed, you can see the detailed error message by clicking on the icon in the error column. 

![Screenshot of a notification with error details including error code, failure type, and error details.](<../../_media/activity_run_error_b6c8ef.png>)

### Promote user properties to monitor

Promote any pipeline activity property as a user property so that it becomes an entity that you monitor. For example, you can promote the **Source** and **Destination** properties of the copy activity in your pipeline as user properties.

> **Note**
> You can only promote up to five pipeline activity properties as user properties.

![Screenshot of create user properties.](<../../_media/promote_user_properties_0a5647.png>)

After you create the user properties, you can monitor them in the monitoring list views.

![Screenshot of add columns for user properties to the activity runs list.](<../../_media/choose_user_properties_1b0935.png>)

 If the source for the copy activity is a table name, you can monitor the source table name as a column in the list view for activity runs.

![Screenshot of activity runs list with columns for user properties.](<../../_media/view_user_properties_a718aa.png>)
