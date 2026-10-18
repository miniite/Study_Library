---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_data_explorer/03_Create_a_linked_service_to_Azure_D"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from Azure Data Explorer using Azure Data Factory or Synapse Analytics - Create a linked service to Azure Data Explorer using UI

[← Getting started](<02_Getting_started.md>) · [Linked service properties →](<04_Linked_service_properties.md>) · section 3/7 of [Copy data to or from Azure Data Explorer using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to copy or transform data in Azure Data Explorer by using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Azure Data Explorer in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then select New:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for Explorer and select the Azure Data Explorer (Kusto) connector.

    ![Screenshot of the Azure Data Explorer (Kusto) connector.](<../../_media/azure_data_explorer_connector_7da62d.png>)    

1. Configure the service details, test the connection, and create the new linked service.

    ![Screenshot of linked service configuration for Azure Data Explorer.](<../../_media/configure_azure_data_explorer_linked_ser_67da71.png>)

## Connector configuration details

The following sections provide details about properties that are used to define entities specific to Azure Data Explorer connector.
