---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_data_explorer"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from Azure Data Explorer using Azure Data Factory or Synapse Analytics

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy or transform data in Azure Data Explorer by using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [KQL activity](https://learn.microsoft.com/en-us/fabric/data-factory/kql-activity).

This article describes how to use the copy activity in Azure Data Factory and Synapse Analytics pipelines to copy data to or from [Azure Data Explorer](https://learn.microsoft.com/en-us/azure/data-explorer/data-explorer-overview). It builds on the [copy activity overview](<../copy_activity_overview/_index.md>) article, which offers a general overview of copy activity.

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Azure Data Explorer connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-azure-data-explorer-overview).

>**Tip**
>To learn more about Azure Data Explorer integration with the service generally read [Integrate Azure Data Explorer](https://learn.microsoft.com/en-us/azure/data-explorer/data-factory-integration).

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Getting started](<02_Getting_started.md>)
3. [Create a linked service to Azure Data Explorer using UI](<03_Create_a_linked_service_to_Azure_D.md>)
4. [Linked service properties](<04_Linked_service_properties.md>)
5. [Dataset properties](<05_Dataset_properties.md>)
6. [Copy activity properties](<06_Copy_activity_properties.md>)
7. [Mapping data flow properties](<07_Mapping_data_flow_properties.md>)
