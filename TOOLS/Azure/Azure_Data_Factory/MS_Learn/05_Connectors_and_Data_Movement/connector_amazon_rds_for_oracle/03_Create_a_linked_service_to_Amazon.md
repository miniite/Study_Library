---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_amazon_rds_for_oracle/03_Create_a_linked_service_to_Amazon"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-rds-for-oracle"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Amazon RDS for Oracle by using Azure Data Factory or Azure Synapse Analytics - Create a linked service to Amazon RDS for Oracle using UI

[← Prerequisites](<02_Prerequisites.md>) · [Linked service properties →](<04_Linked_service_properties.md>) · section 3/10 of [Copy data from Amazon RDS for Oracle by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how to copy data from Amazon RDS for Oracle to supported sink stores, using Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-rds-for-oracle](https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-rds-for-oracle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Amazon RDS for Oracle in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then click New:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

1. Search for Amazon RDS for Oracle and select the Amazon RDS for Oracle connector.

    ![Screenshot of the Amazon RDS for Oracle connector.](<../../_media/amazon_rds_for_oracle_connector_752c7a.png>)    

1. Configure the service details, test the connection, and create the new linked service.

    ![Screenshot of linked service configuration for Amazon RDS for Oracle.](<../../_media/configure_amazon_rds_for_oracle_linked_s_6d0d86.png>)

## Connector configuration details

The following sections provide details about properties that are used to define entities specific to the Amazon RDS for Oracle connector.
