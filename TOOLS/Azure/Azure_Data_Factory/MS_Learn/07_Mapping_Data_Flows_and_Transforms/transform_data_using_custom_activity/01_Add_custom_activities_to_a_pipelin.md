---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_using_custom_activity/01_Add_custom_activities_to_a_pipelin"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-custom-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use custom activities in an Azure Data Factory or Azure Synapse Analytics pipeline - Add custom activities to a pipeline with UI + Azure Batch linked service

[← overview](<_index.md>) · [Custom activity →](<02_Custom_activity.md>) · section 1/6 of [Use custom activities in an Azure Data Factory or Azure Synapse Analytics pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to create custom activities by using .NET, and then use the activities in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-custom-activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-custom-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Add custom activities to a pipeline with UI

To use a Custom activity in a pipeline, complete the following steps:

1. Search for _Custom_ in the pipeline Activities pane, and drag a Custom activity to the pipeline canvas.
1. Select the new Custom activity on the canvas if it is not already selected.
1. Select the  **Azure Batch** tab to select or create a new Azure Batch linked service that will execute the custom activity.

   ![Shows the UI for a Custom activity.](<../../_media/custom_activity_e7b8ff.png>)

1. Select the **Settings** tab and specify a command to be executed on the Azure Batch, and optional advanced details.

   ![Shows the UI for the Settings tab for a Custom activity.](<../../_media/custom_activity_settings_15ddd8.png>)

The following JSON defines a sample Azure Batch linked service. For details, see [Supported compute environments](<../compute_linked_services/_index.md>)

```json
{
    "name": "AzureBatchLinkedService",
    "properties": {
        "type": "AzureBatch",
        "typeProperties": {
            "accountName": "batchaccount",
            "accessKey": {
                "type": "SecureString",
                "value": "access key"
            },
            "batchUri": "https://batchaccount.region.batch.azure.com",
            "poolName": "poolname",
            "linkedServiceName": {
                "referenceName": "StorageLinkedService",
                "type": "LinkedServiceReference"
            }
        }
    }
}
```

 To learn more about Azure Batch linked service, see [Compute linked services](<../compute_linked_services/_index.md>) article.
