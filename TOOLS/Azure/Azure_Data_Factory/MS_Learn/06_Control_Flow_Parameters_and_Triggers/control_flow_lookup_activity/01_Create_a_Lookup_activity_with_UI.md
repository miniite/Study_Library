---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/01_Create_a_Lookup_activity_with_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-lookup-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lookup activity in Azure Data Factory and Azure Synapse Analytics - Create a Lookup activity with UI

[← overview](<_index.md>) · [Supported capabilities →](<02_Supported_capabilities.md>) · section 1/6 of [Lookup activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use the Lookup Activity in Azure Data Factory and Azure Synapse Analytics to look up a value from an external source. This output can be further referenced by succeeding activities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-lookup-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-lookup-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use a Lookup activity in a pipeline, complete the following steps:

1. Search for _Lookup_ in the pipeline Activities pane, and drag a Lookup activity to the pipeline canvas.
1. Select the new Lookup activity on the canvas if it is not already selected, and its  **Settings** tab, to edit its details.

   ![Shows the UI for a Lookup activity.](<../../_media/lookup_activity_232663.png>)

1. Choose an existing source dataset or select the **New** button to create a new one.
1. The options for identifying rows to include from the source dataset will vary based on the dataset type.  The example above shows the configuration options for a delimited text dataset.  Below are examples of configuration options for an Azure SQL table dataset and an OData dataset.

   ![Shows the configuration options in the Lookup activity for an Azure SQL table dataset.](<../../_media/azure_sql_dataset_36d164.png>)

   ![Shows the configuration options in the Lookup activity for an OData dataset.](<../../_media/odata_dataset_0ef61e.png>)
