---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_google_bigquery_legacy/02_Create_a_linked_service_to_Google"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-google-bigquery-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Google BigQuery V1 using Azure Data Factory or Synapse Analytics - Create a linked service to Google BigQuery using UI

[← Supported capabilities](<01_Supported_capabilities.md>) · [Linked service properties →](<03_Linked_service_properties.md>) · section 2/6 of [Copy data from Google BigQuery V1 using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to copy data from Google BigQuery V1 to supported sink data stores by using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-google-bigquery-legacy](https://learn.microsoft.com/en-us/azure/data-factory/connector-google-bigquery-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Google BigQuery in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then click New:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for Google and select the Google BigQuery connector.

    ![Screenshot of the Google BigQuery connector.](<../../_media/google_bigquery_legacy_connector_c871bf.png>)    

1. Configure the service details, test the connection, and create the new linked service.

    ![Screenshot of linked service configuration for Google BigQuery.](<../../_media/configure_google_bigquery_legacy_linked_f6ee74.png>)

## Connector configuration details

The following sections provide details about properties that are used to define entities specific to the Google BigQuery connector.
