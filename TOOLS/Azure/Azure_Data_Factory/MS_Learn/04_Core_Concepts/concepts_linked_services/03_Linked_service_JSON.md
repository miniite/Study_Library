---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_linked_services/03_Linked_service_JSON"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-linked-services"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Linked services in Azure Data Factory and Azure Synapse Analytics - Linked service JSON

[← Linked service with UI](<02_Linked_service_with_UI.md>) · [Create linked services →](<04_Create_linked_services.md>) · section 3/4 of [Linked services in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about linked services in Azure Data Factory and Azure Synapse Analytics. Linked services link compute and data stores to the service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-linked-services](https://learn.microsoft.com/en-us/azure/data-factory/concepts-linked-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A linked service is defined in JSON format as follows:

```json
{
    "name": "<Name of the linked service>",
    "properties": {
        "type": "<Type of the linked service>",
        "typeProperties": {
              "<data store or compute-specific type properties>"
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```

The following table describes properties in the above JSON:

Property | Description | Required |
-------- | ----------- | -------- |
name | Name of the linked service. See [Naming rules](<../naming_rules.md>). |  Yes |
type | Type of the linked service. For example: AzureBlobStorage (data store) or AzureBatch (compute). See the description for typeProperties. | Yes |
typeProperties | The type properties are different for each data store or compute. <br /><br /> For the supported data store types and their type properties, see the [connector overview](<../../05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>) article. Navigate to the data store connector article to learn about type properties specific to a data store. <br /><br /> For the supported compute types and their type properties, see [Compute linked services](<../../07_Mapping_Data_Flows_and_Transforms/compute_linked_services/_index.md>). | Yes |
connectVia | The [Integration Runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) to be used to connect to the data store. You can use Azure Integration Runtime or Self-hosted Integration Runtime (if your data store is located in a private network). If not specified, it uses the default Azure Integration Runtime. | No

## Linked service example

The following linked service is an Azure Blob Storage linked service. Notice that the type is set to Azure Blob Storage. The type properties for the Azure Blob Storage linked service include a connection string. The service uses this connection string to connect to the data store at runtime.

```json
{
    "name": "AzureBlobStorageLinkedService",
    "properties": {
        "type": "AzureBlobStorage",
        "typeProperties": {
            "connectionString": "DefaultEndpointsProtocol=https;AccountName=<accountname>;AccountKey=<accountkey>"
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```
