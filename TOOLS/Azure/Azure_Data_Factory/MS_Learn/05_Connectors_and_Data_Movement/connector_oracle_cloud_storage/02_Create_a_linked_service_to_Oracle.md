---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_oracle_cloud_storage/02_Create_a_linked_service_to_Oracle"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle-cloud-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Oracle Cloud Storage using Azure Data Factory or Synapse Analytics - Create a linked service to Oracle Cloud Storage using UI

[← Supported capabilities](<01_Supported_capabilities.md>) · [Linked service properties →](<03_Linked_service_properties.md>) · section 2/6 of [Copy data from Oracle Cloud Storage using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about how to copy data from Oracle Cloud Storage to supported sink data stores using an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle-cloud-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle-cloud-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Oracle Cloud Storage in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then select New:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for Oracle and select the Oracle Cloud Storage connector.

   ![Screenshot of the Oracle Cloud Storage connector.](<../../_media/oracle_cloud_storage_connector_4ca657.png>)    

1. Configure the service details, test the connection, and create the new linked service.

   ![Screenshot of linked service configuration for Oracle Cloud Storage.](<../../_media/configure_oracle_cloud_storage_linked_se_3b67c0.png>)

## Connector configuration details

The following sections provide details about properties that are used to define entities specific to Oracle Cloud Storage.
