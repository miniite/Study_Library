---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/delete_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/delete-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delete Activity in Azure Data Factory and Azure Synapse Analytics

**Learn page, split into 9 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/delete-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to delete files in various file stores with the Delete Activity in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/delete-activity](https://learn.microsoft.com/en-us/azure/data-factory/delete-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> The Fabric equivalent of Delete activity is Delete Data activity. For configuration details, see [Delete Data activity](https://learn.microsoft.com/en-us/fabric/data-factory/delete-data-activity).

You can use the Delete Activity in Azure Data Factory to delete files or folders from on-premises storage stores or cloud storage stores. Use this activity to clean up or archive files when they're no longer needed.

> **Warning**
> Deleted files or folders cannot be restored (unless the storage has soft-delete enabled). Be cautious when using the Delete activity to delete files or folders.

## Sections (read in order)

1. [Best practices](<01_Best_practices.md>)
2. [Create a Delete activity with UI](<02_Create_a_Delete_activity_with_UI.md>)
3. [Type properties](<03_Type_properties.md>)
4. [Monitoring](<04_Monitoring.md>)
5. [Examples of using the Delete activity - Delete specific folders or files](<05_Examples_of_using_the_Delete_activ.md>)
6. [Examples of using the Delete activity - Periodically clean up the time-partitioned folder or files](<06_Examples_of_using_the_Delete_activ.md>)
7. [Examples of using the Delete activity - Clean up the expired files that were last modified before 2018.1.1](<07_Examples_of_using_the_Delete_activ.md>)
8. [Examples of using the Delete activity - Move files by chaining the Copy activity and the Delete activity](<08_Examples_of_using_the_Delete_activ.md>)
9. [Known limitations](<09_Known_limitations.md>)
