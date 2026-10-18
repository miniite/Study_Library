---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_amazon_s3_compatible_storage/02_Create_a_linked_service_to_Amazon"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-s3-compatible-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Amazon S3 Compatible Storage by using Azure Data Factory or Synapse Analytics - Create a linked service to Amazon S3 Compatible Storage using UI

[← Supported capabilities](<01_Supported_capabilities.md>) · [Linked service properties →](<03_Linked_service_properties.md>) · section 2/6 of [Copy data from Amazon S3 Compatible Storage by using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about how to copy data from Amazon S3 Compatible Storage to supported sink data stores using an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-s3-compatible-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-s3-compatible-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Amazon S3 Compatible Storage in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then select New:

    # [Azure Data Factory](#tab/data-factory)

    ![Create a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Create a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for Amazon and select the Amazon S3 Compatible Storage connector.

   ![Select the Amazon S3 Compatible Storage connector.](<../../_media/amazon_s3_compatible_storage_connector_640d4c.png>)    

1. Configure the service details, test the connection, and create the new linked service.

   ![Configure a linked service to Amazon S3 Compatible Storage.](<../../_media/configure_amazon_s3_compatible_storage_l_36a747.png>)

## Connector configuration details

The following sections provide details about properties that are used to define entities specific to Amazon S3 Compatible Storage.
