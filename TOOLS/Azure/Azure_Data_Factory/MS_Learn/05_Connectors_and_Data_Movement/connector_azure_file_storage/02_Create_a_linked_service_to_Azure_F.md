---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_file_storage/02_Create_a_linked_service_to_Azure_F"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from or to Azure Files by using Azure Data Factory - Create a linked service to Azure Files using UI

[← Supported capabilities](<01_Supported_capabilities.md>) · [Linked service properties →](<03_Linked_service_properties.md>) · section 2/18 of [Copy data from or to Azure Files by using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/18)** - Learn how to copy data from Azure Files to supported sink data stores (or) from supported source data stores to Azure Files by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Azure Files in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then click New:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for file and select the connector for Azure Files labeled *Azure File Storage*.

    ![Screenshot of the Azure File Storage connector.](<../../_media/azure_file_storage_connector_642452.png>)    

1. Configure the service details, test the connection, and create the new linked service.

    ![Screenshot of linked service configuration for an Azure File Storage.](<../../_media/configure_azure_file_storage_linked_serv_4a5303.png>)

## Connector configuration details

The following sections provide details about properties that are used to define entities specific to Azure Files.
