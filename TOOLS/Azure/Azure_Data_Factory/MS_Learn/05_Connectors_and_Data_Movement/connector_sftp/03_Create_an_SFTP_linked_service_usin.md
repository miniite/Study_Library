---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_sftp/03_Create_an_SFTP_linked_service_usin"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-sftp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in SFTP server using Azure Data Factory or Azure Synapse Analytics - Create an SFTP linked service using UI

[← Prerequisites](<02_Prerequisites.md>) · [Linked service properties →](<04_Linked_service_properties.md>) · section 3/12 of [Copy and transform data in SFTP server using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - Learn how to copy data from and to SFTP server, and transform data in SFTP server using Azure Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-sftp](https://learn.microsoft.com/en-us/azure/data-factory/connector-sftp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create an SFTP linked service in the Azure portal UI.

1. Browse to the **Manage** tab in your Azure Data Factory or Synapse workspace and select **Linked Services**, then select **New**:

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot of creating a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot of creating a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for SFTP and select the SFTP connector.

    ![Screenshot of the SFTP connector.](<../../_media/sftp_connector_0c5a80.png>)    

1. Configure the service details, test the connection, and create the new linked service.

    ![Screenshot of configuration for an SFTP linked service.](<../../_media/configure_sftp_linked_service_cabd69.png>)

After the connection test succeeds, the SFTP linked service appears under **Linked services** and is ready to use in datasets and pipelines.

## Connector configuration details

The following sections provide details about properties that are used to define entities specific to SFTP.
