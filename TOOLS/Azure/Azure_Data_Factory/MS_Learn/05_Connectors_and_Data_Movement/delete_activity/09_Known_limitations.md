---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/delete_activity/09_Known_limitations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/delete-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delete Activity in Azure Data Factory and Azure Synapse Analytics - Known limitations

[← Examples of using the Delete activity - Move files by chaining the Copy activity and the Delete activity](<08_Examples_of_using_the_Delete_activ.md>) · [overview ↑](<_index.md>) · section 9/9 of [Delete Activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn how to delete files in various file stores with the Delete Activity in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/delete-activity](https://learn.microsoft.com/en-us/azure/data-factory/delete-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Delete activity doesn't support deleting list of folders described by wildcard.

- When using file attribute filter in delete activity: modifiedDatetimeStart and modifiedDatetimeEnd to select files to be deleted, make sure to set "wildcardFileName": "*" in delete activity as well.

## Related content

Learn more about moving files in Azure Data Factory and Synapse pipelines.

- [Copy Data tool](<../copy_data_tool/_index.md>)
