---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/how_to_manage_studio_preview_exp/02_Current_Preview_Updates"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-manage-studio-preview-exp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Azure Data Factory studio preview experience - Current Preview Updates

[← How to enable/disable preview experience](<01_How_to_enable_disable_preview_expe.md>) · [Provide feedback →](<03_Provide_feedback.md>) · section 2/3 of [Manage Azure Data Factory studio preview experience](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn more about the Azure Data Factory studio preview experience.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-manage-studio-preview-exp](https://learn.microsoft.com/en-us/azure/data-factory/how-to-manage-studio-preview-exp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[**Dataflow data first experimental view**](#dataflow-data-first-experimental-view)
   * [Configuration panel](#configuration-panel)
   * [Transformation settings](#transformation-settings)
   * [Data preview](#data-preview)

   [**CI/CD experimental view**](#cicd-experimental-view)
   * [Autosave](#auto-save)
	
   [**Pipeline experimental view**](#pipeline-experimental-view)
   * [Dynamic content flyout](#dynamic-content-flyout)
   * [Linked service for Web activity] (#linked-service-web-activity)

   [**Monitoring experimental view**](#monitoring-experimental-view)
   * [Error message relocation to Status column](#error-message-relocation-to-status-column)
   * [Simplified default monitoring view](#simplified-default-monitoring-view)

### Dataflow data-first experimental view

UI (user interfaces) changes have been made to mapping data flows. These changes were made to simplify and streamline the dataflow creation process so that you can focus on what your data looks like. 

The dataflow authoring experience remains the same as detailed [here](https://aka.ms/adfdataflows), except for certain areas detailed below. 

To see the data-first experimental view, you need to follow these steps to enable it. By default, users see the **Classic** style. 

> **Note**
> To enable the data-first view, you'll need to enable the preview experience in your settings and you'll need an active Data flow debug session. 

In your data flow editor, you can find several canvas tools on the right side like the **Search** tool, **Zoom** tool, and **Multi-select** tool. 

![Screenshot of the data flow editing canvas.](<../../_media/data_factory_preview_experience_28_009ede.png>)

You'll see a new icon under the **Multi-select** tool. This is how you can toggle between the **Classic** and the **Data-first** views. 

![Screenshot of data flow canvas options with button to switch views highlighted.](<../../_media/data_factory_preview_experience_29_327770.png>)

#### Configuration panel

The configuration panel for transformations has now been simplified. Previously, the configuration panel showed settings specific to the selected transformation. 
Now, for each transformation, the configuration panel will only have **Data Preview** that will automatically refresh when changes are made to transformations. 

![Screenshot of the configuration panel with only a Data preview tab.](<../../_media/data_factory_preview_experience_6_a7f111.png>)
  
If no transformation is selected, the panel will show the pre-existing data flow configurations: **Parameters** and **Settings**.  

#### Transformation settings

Settings specific to a transformation will now show in a pop-up instead of the configuration panel. With each new transformation, a corresponding pop-up will automatically appear. 
 
![Screenshot of a pop-up with settings specific to the data flow transformation.](<../../_media/data_factory_preview_experience_7_8f1288.png>)
  
 You can also find the settings by clicking the gear button in the top right corner of the transformation activity.
 
![Screenshot of a data flow source transformation with the settings gear in the top right corner highlighted.](<../../_media/data_factory_preview_experience_8_bb219c.png>)
 
#### Data preview

If debug mode is on, **Data Preview** in the configuration panel will give you an interactive snapshot of the data at each transform. 
**Data preview** now includes Elapsed time (seconds) to show how long your data preview took to load. 
Columns can be rearranged by dragging a column by its header. You can also sort columns using the arrows next to the column titles and you can export data preview data using **Export to CSV** on the banner above column headers. 

![Screenshot of Data preview with Export button in the top right corner of the banner and Elapsed Time highlighted in the bottom left corner of the screen.](<../../_media/data_factory_preview_experience_9_be2592.png>)

### CI/CD experimental view

#### Auto Save

You now have the option to enable **Auto Save** when you have a Git repository configured for your factory. This allows you to save changes to your factory automatically while developing.

To enable **Auto save**, click the toggle button found in the top banner of your screen. 

![Screenshot of the Auto Save toggle button in the top banner of the screen.](<../../_media/data_factory_preview_experience_42_763c9d.png>)

Review the pop-up and click **Yes**.

![Screenshot of the Auto Save confirmation pop-up.](<../../_media/data_factory_preview_experience_43_a00859.png>)

When **Auto Save** is enabled, the toggle button shows as blue.

![Screenshot of the enabled Auto Save toggle button in the top banner of the screen.](<../../_media/data_factory_preview_experience_44_8134e5.png>)

### Pipeline experimental view

UI (user interface) changes have been made to activities in the pipeline editor canvas. These changes were made to simplify and streamline the pipeline creation process. 

#### Dynamic content flyout

A new flyout has been added to make it easier to set dynamic content in your pipeline activities without having to use the expression builder. The dynamic content flyout is currently supported in these activities and settings: 

| **Activity** | **Setting name** |
| --- | --- |
| Azure Function | Function Name |
| Databricks-Notebook | Notebook path |
| Databricks-Jar | Main class name |
| Databricks-Python | Python file |
| Fail | Fail message |
| Fail | Error code |
| Web | Url |
| Webhook | Url |
| Wait | Wait time in seconds |
| Filter | Items |
| Filter | Conditions |
| ForEach | Items |
| If/Switch/Until | Expression |

In supported activities, you'll see an icon next to the setting. Clicking this icon opens up the flyout where you can choose your dynamic content. 

![Screenshot of the new dynamic content flyout icon.](<../../_media/data_factory_preview_experience_32_1d0f1d.png>)

![Screenshot of the new dynamic content flyout with dynamic content options to choose.](<../../_media/data_factory_preview_experience_33_26151e.png>)

#### Linked service for Web activity

There are new settings available for the Web activity. 

By default, the **Connection type** will be set to **Inline**, but you can choose to select **Linked service**. Doing so allows you to reference a REST linked service for authentication purposes.

![Screenshot of the new Web activity settings.](<../../_media/data_factory_preview_experience_45_d847bb.png>)

After selecting **Linked service**, use the drop-down menu to select an existing linked service or click **New** to create a new linked service. 

![Screenshot of the Web activity settings with Linked service selected.](<../../_media/data_factory_preview_experience_46_064f88.png>)

![Screenshot of the fly-out for setting up a new linked service.](<../../_media/data_factory_preview_experience_47_c1cfa9.png>)

### Monitoring experimental view

UI (user interfaces) changes have been made to the monitoring page. These changes were made to simplify and streamline your monitoring experience.
The monitoring experience remains the same as detailed [here](<../monitor_visually/_index.md>), except for items detailed in the following section. 

#### Error message relocation to Status column

> **Note**
> This feature is now generally available in the ADF studio.  

To make it easier for you to view errors when you see a **Failed** pipeline run, error messages have been relocated to the **Status** column.

Find the error icon in the pipeline monitoring page and in the pipeline **Output** tab after debugging your pipeline. 

![Screenshot of the new error message location in pipeline debug output.](<../../_media/data_factory_preview_experience_31_a00495.png>)

![Screenshot of the new error message location in pipeline monitoring details.](<../../_media/data_factory_preview_experience_30_81d9a6.png>)

#### Simplified default monitoring view 

The default monitoring view has been simplified with fewer default columns. You can add/remove columns if you’d like to personalize your monitoring view. Changes to the default will be cached.

![Screenshot of the new default column view on the monitoring page.](<../../_media/data_factory_preview_experience_20_d19a1c.png>)

**Default columns**

| **Column name** | **Description** |
| --- | --- |
| Pipeline Name | Name of the pipeline |
| Run Start | Start date and time for the pipeline run (MM/DD/YYYY, HH:MM:SS AM/PM) |
| Duration | Run duration (HH:MM:SS) |
| Triggered By | The name of the trigger that started the pipeline |
| Status | **Failed**, **Succeeded**, **In Progress**, **Cancelled**, or **Queued** |
| Parameters | Parameters for the pipeline run (name/value pairs) |
| Error | If the pipeline failed, the run error |
| Run ID | ID of the pipeline run |

You can edit your default view by clicking **Edit Columns**. 

![Screenshot of the Edit Columns button in the center of the top row.](<../../_media/data_factory_preview_experience_21_9c2df4.png>)

Add columns by clicking **Add column** or remove columns by clicking the trashcan icon. 

![Screenshot of the Add column button and trashcan icon to edit column view.](<../../_media/data_factory_preview_experience_22_ca2f5f.png>)

You can also now view **Pipeline run details** in a new pane in the detailed pipeline monitoring view by clicking **View run detail**.

![Screenshot of the new Pipeline run details pane in the detailed monitoring view.](<../../_media/data_factory_preview_experience_41_d220ff.png>)
