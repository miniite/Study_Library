---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_snowflake_legacy/03_Create_a_linked_service_to_Snowfla"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Snowflake V1 using Azure Data Factory or Azure Synapse Analytics - Create a linked service to Snowflake using UI

[← Prerequisites](<02_Prerequisites.md>) · [Linked service properties →](<04_Linked_service_properties.md>) · section 3/8 of [Copy and transform data in Snowflake V1 using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to copy and transform data in Snowflake V1 using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake-legacy](https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Snowflake in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then select New:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for Snowflake and select the Snowflake connector.

    ![Screenshot of the Snowflake connector.](<../../_media/snowflake_legacy_connector_18a152.png>)    

1. Configure the service details, test the connection, and create the new linked service.

    ![Screenshot of linked service configuration for Snowflake.](<../../_media/configure_snowflake_legacy_linked_servic_7cdc73.png>)

## Connector configuration details

The following sections provide details about properties that define entities specific to a Snowflake connector.
