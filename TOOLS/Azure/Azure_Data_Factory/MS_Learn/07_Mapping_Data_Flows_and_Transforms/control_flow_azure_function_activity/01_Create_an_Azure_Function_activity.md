---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/control_flow_azure_function_activity/01_Create_an_Azure_Function_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Function activity in Azure Data Factory - Create an Azure Function activity with UI

[← overview](<_index.md>) · [Azure Function linked service →](<02_Azure_Function_linked_service.md>) · section 1/5 of [Azure Function activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use the Azure Function activity to run an Azure Function in an Azure Data Factory or Azure Synapse Analytics pipeline
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use an Azure Function activity in a pipeline, complete the following steps:

1. Expand the Azure Function section of the pipeline Activities pane, and drag an Azure Function activity to the pipeline canvas.

1. Select the new Azure Function activity on the canvas if it isn't already selected, and its  **Settings** tab, to edit its details.

   ![Screenshot of the UI for an Azure Function activity.](<../../_media/azure_function_activity_configuration_31911d.png>)

1. If you don't already have an Azure Function linked service defined, select New to create a new one. In the new Azure Function linked service pane, choose your existing Azure Function App url and provide a Function Key.

   ![Screenshot of the new Azure Function linked service creation pane.](<../../_media/new_azure_function_linked_service_4201e0.png>)

1. After selecting the Azure Function linked service, provide the function name and other details to complete the configuration.
