---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_oracle/03_Create_a_linked_service_to_Oracle"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from and to Oracle by using Azure Data Factory or Azure Synapse Analytics - Create a linked service to Oracle using UI

[← Prerequisites](<02_Prerequisites.md>) · [Linked service properties →](<04_Linked_service_properties.md>) · section 3/10 of [Copy data from and to Oracle by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how to copy data from supported source stores to an Oracle database, or from Oracle to supported sink stores, using Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle](https://learn.microsoft.com/en-us/azure/data-factory/connector-oracle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Oracle in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then click New:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for Oracle and select the Oracle connector.

    ![Screenshot of the Oracle connector.](<../../_media/oracle_connector_915e01.png>)    

1. Configure the service details, test the connection, and create the new linked service.

    ![Screenshot of linked service configuration for Oracle.](<../../_media/configure_oracle_linked_service_8f2acc.png>)

## Connector configuration details

The following sections provide details about properties that are used to define entities specific to the Oracle connector.
