---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_quickbooks/02_Create_a_linked_service_to_QuickBo"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from QuickBooks Online by using Azure Data Factory or Azure Synapse Analytics - Create a linked service to QuickBooks by using the UI

[← Supported capabilities](<01_Supported_capabilities.md>) · [Linked service properties →](<03_Linked_service_properties.md>) · section 2/6 of [Copy data from QuickBooks Online by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to copy data from QuickBooks Online to supported sink data stores by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks](https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In the [Azure portal](https://ms.portal.azure.com/), go to your Azure Data Factory or Azure Synapse workspace.

1. Go to the **Manage** tab, select **Linked services**, and then select **New**.

   # [Azure Data Factory](#tab/data-factory)

   ![Screenshot of selections for creating a new linked service for Azure Data Factory.](<../../_media/new_linked_service_496567.png>)

   # [Azure Synapse](#tab/synapse-analytics)

   ![Screenshot of selections for creating a new linked service for Azure Synapse.](<../../_media/new_linked_service_synapse_28faa6.png>)

1. Search for **QuickBooks**, and then select the QuickBooks connector.

   ![Screenshot of search results for the QuickBooks connector.](<../../_media/quickbooks_connector_cdecf8.png>)

1. Configure the service details, test the connection, and create the new linked service.

   ![Screenshot of the pane for linked service configuration for QuickBooks.](<../../_media/configure_quickbooks_linked_service_3e9f34.png>)

## Connector configuration details

You use properties to define Data Factory entities that are specific to the QuickBooks connector.
