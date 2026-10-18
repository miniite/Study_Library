---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_microsoft_fabric_warehouse/03_Create_a_Microsoft_Fabric_Warehous"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-warehouse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Microsoft Fabric Warehouse using Azure Data Factory or Azure Synapse Analytics - Create a Microsoft Fabric Warehouse linked service using UI

[← Linked service properties](<02_Linked_service_properties.md>) · [Dataset properties →](<04_Dataset_properties.md>) · section 3/9 of [Copy and transform data in Microsoft Fabric Warehouse using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn how to copy and transform data to and from Microsoft Fabric Warehouse using Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-warehouse](https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-warehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a Microsoft Fabric Warehouse linked service in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then select New:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

1. Search for Warehouse and select the connector.

    ![Screenshot showing select Microsoft Fabric Warehouse connector.](<../../_media/microsoft_fabric_warehouse_connector_1492c4.png>)

1. Configure the service details, test the connection, and create the new linked service.

    ![Screenshot of configuration for Microsoft Fabric Warehouse linked service.](<../../_media/configure_microsoft_fabric_warehouse_lin_3e42cd.png>)
