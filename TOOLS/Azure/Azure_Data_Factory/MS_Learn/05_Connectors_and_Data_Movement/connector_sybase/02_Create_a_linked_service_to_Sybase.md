---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_sybase/02_Create_a_linked_service_to_Sybase"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-sybase"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Sybase using Azure Data Factory or Synapse Analytics - Create a linked service to Sybase using UI

[← Supported capabilities](<01_Supported_capabilities.md>) · [Linked service properties →](<03_Linked_service_properties.md>) · section 2/5 of [Copy data from Sybase using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to copy data from Sybase to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-sybase](https://learn.microsoft.com/en-us/azure/data-factory/connector-sybase); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Sybase in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then select New:

    # [Azure Data Factory](#tab/data-factory)

    ![Create a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Create a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for Sybase and select the Sybase connector.

   ![Select the Sybase connector.](<../../_media/sybase_connector_cf9b71.png>)    

1. Configure the service details, test the connection, and create the new linked service.

   ![Configure a linked service to Sybase.](<../../_media/configure_sybase_linked_service_ddb3f7.png>)

## Connector configuration details

The following sections provide details about properties that are used to define Data Factory entities specific to Sybase connector.
