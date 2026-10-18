---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_validation_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-validation-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Validation activity in Azure Data Factory and Synapse Analytics pipelines

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-validation-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - The Validation activity in Azure Data Factory and Synapse Analytics delays execution of the pipeline until a dataset is validated with user-defined criteria.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-validation-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-validation-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

You can use a Validation in a pipeline to ensure the pipeline only continues execution once it validates the attached dataset reference exists, that it meets the specified criteria, or times out.

## Create a Validation activity with UI

To use a Validation activity in a pipeline, complete the following steps:

1. Search for _Validation_ in the pipeline Activities pane, and drag a Validation activity to the pipeline canvas.
1. Select the new Validation activity on the canvas if it isn't already selected, and its  **Settings** tab, to edit its details.
![Screenshot shows the UI for a Validation activity.](<../_media/validation_activity_04192d.png>)
1. Select a dataset, or define a new one by selecting the New button.  For file based datasets like the delimited text example above, you can select either a specific file, or a folder.  When a folder is selected, the Validation activity allows you to ignore validation of the existence of child items in the folder, or require whether child items exist or not.
1. The output of the Validation activity can be used as an input to any other activities, and referenced within those activities for any of their properties using dynamic expressions.

## Syntax

```json

{
"name": "Validation_Activity",
"type": "Validation",
"typeProperties": {
"dataset": {
"referenceName": "Storage_File",
"type": "DatasetReference"
},
"timeout": "0.12:00:00",
"sleep": 10,
"minimumSize": 20
}
},
{
"name": "Validation_Activity_Folder",
"type": "Validation",
"typeProperties": {
"dataset": {
"referenceName": "Storage_Folder",
"type": "DatasetReference"
},
"timeout": "0.12:00:00",
"sleep": 10,
"childItems": true
}
}

```
## Type properties

|Property | Description | Allowed values | Required|
|-------- | ----------- | -------------- | --------|
|name | Name of the 'Validation' activity | String | Yes |
|type | Must be set to  **Validation**. | String | Yes |
|dataset | Activity blocks execution until it has validated this dataset reference exists and that it meets the specified criteria, or timeout has been reached. Dataset provided should support "MinimumSize" or "ChildItems" property. | Dataset reference | Yes |
|timeout | Specifies the timeout for the activity to run. If no value is specified, default value is 12 hours ("0.12:00:00"). Format is d.hh:mm:ss | String | No |
|sleep | A delay in seconds between validation attempts. If no value is specified, default value is 10 seconds. | Integer | No |
|childItems | Checks if the folder has child items.<br/>**true**: Validates the folder exists and has items. Blocks until at least one item is present in the folder or timeout value is reached.<br/>**false**: Validates the folder exists and is empty. Blocks until folder is empty or until timeout value is reached. If no value is specified, activity will block until the folder exists or until timeout is reached. | Boolean | No |
|minimumSize | Minimum size of a file in bytes. If no value is specified, default value is 0 bytes | Integer | No |

## Related content
See other supported control flow activities:

- [If Condition Activity](<control_flow_if_condition_activity/_index.md>)
- [Execute Pipeline Activity](<control_flow_execute_pipeline_activity.md>)
- [For Each Activity](<control_flow_for_each_activity/_index.md>)
- [Get Metadata Activity](<control_flow_get_metadata_activity/_index.md>)
- [Lookup Activity](<control_flow_lookup_activity/_index.md>)
- [Web Activity](<control_flow_web_activity/_index.md>)
- [Until Activity](<control_flow_until_activity/_index.md>)
