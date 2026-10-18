---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/delete_activity/02_Create_a_Delete_activity_with_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/delete-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delete Activity in Azure Data Factory and Azure Synapse Analytics - Create a Delete activity with UI

[← Best practices](<01_Best_practices.md>) · [Type properties →](<03_Type_properties.md>) · section 2/9 of [Delete Activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn how to delete files in various file stores with the Delete Activity in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/delete-activity](https://learn.microsoft.com/en-us/azure/data-factory/delete-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use a Delete activity in a pipeline, complete the following steps:

1. Search for _Delete_ in the pipeline Activities pane, and drag a Delete activity to the pipeline canvas.
1. Select the new Delete activity on the canvas if it isn't already selected, and its  **Source** tab, to edit its details.

   ![Shows the UI for a Delete activity.](<../../_media/delete_activity_b25fc8.png>)

1. Select an existing or create a new Dataset specifying the files to be deleted.  If multiple files are selected, optionally enable recursive deletion, which deletes data in any child folders as well.  You can also specify a maximum number of concurrent connections for the operation.
1. Optionally configure logging by selecting the **Logging settings** tab and selecting an existing or creating a new logging account linked service location to log results of the delete operations performed.

   ![Shows the &nbsp;Logging settings&nbsp; tab for a Delete activity.](<../../_media/delete_activity_logging_settings_5826a9.png>)

## Syntax

```json
{
    "name": "DeleteActivity",
    "type": "Delete",
    "typeProperties": {
        "dataset": {
            "referenceName": "<dataset name>",
            "type": "DatasetReference"
        },
        "storeSettings": {
            "type": "<source type>",
            "recursive": true/false,
            "maxConcurrentConnections": <number>
        },
        "enableLogging": true/false,
        "logStorageSettings": {
            "linkedServiceName": {
                "referenceName": "<name of linked service>",
                "type": "LinkedServiceReference"
            },
            "path": "<path to save log file>"
        }
    }
}
```
