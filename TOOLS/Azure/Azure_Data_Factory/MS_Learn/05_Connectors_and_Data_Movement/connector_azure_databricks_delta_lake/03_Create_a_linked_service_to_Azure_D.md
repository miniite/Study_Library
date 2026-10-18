---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_databricks_delta_lake/03_Create_a_linked_service_to_Azure_D"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-databricks-delta-lake"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to and from Azure Databricks Delta Lake using Azure Data Factory or Azure Synapse Analytics - Create a linked service to Azure Databricks Delta Lake using UI

[← Prerequisites](<02_Prerequisites.md>) · [Linked service properties →](<04_Linked_service_properties.md>) · section 3/7 of [Copy data to and from Azure Databricks Delta Lake using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to copy data to and from Azure Databricks Delta Lake by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-databricks-delta-lake](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-databricks-delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Azure Databricks Delta Lake in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then click New:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for delta and select the Azure Databricks Delta Lake connector.

    ![Screenshot of the Azure Databricks Delta Lake connector.](<../../_media/azure_databricks_delta_lake_connector_68ee10.png>)    

1. Configure the service details, test the connection, and create the new linked service.

    ![Screenshot of configuration for an Azure Databricks Delta Lake linked service.](<../../_media/configure_azure_databricks_delta_lake_li_23358b.png>)

## Connector configuration details

The following sections provide details about properties that define entities specific to an Azure Databricks Delta Lake connector.
