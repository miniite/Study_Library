---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_mongodb/02_Create_a_linked_service_to_MongoDB"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from or to MongoDB by using Azure Data Factory or Synapse Analytics - Create a linked service to MongoDB by using the UI

[← Supported capabilities + Prerequisites](<01_Supported_capabilities_Prerequisit.md>) · [Linked service properties →](<03_Linked_service_properties.md>) · section 2/5 of [Copy data from or to MongoDB by using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to copy data from MongoDB to supported sink data stores, or from supported source data stores to MongoDB, using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb](https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to MongoDB in the Azure portal UI.

1. Browse to the **Manage** tab in your Azure Data Factory or Synapse workspace and select **Linked Services**. Then select **New**:

    # [Azure Data Factory](#tab/data-factory)

    ![Create a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Create a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for MongoDB and select the MongoDB connector.

    ![Select the MongoDB connector.](<../../_media/mongodb_connector_0becfc.png>)    

1. Configure the service details, test the connection, and create the new linked service.

    ![Configure a linked service to MongoDB.](<../../_media/configure_mongodb_linked_service_ace58d.png>)

## Connector configuration details

The following sections provide details about properties that are used to define Data Factory entities specific to MongoDB connector.
