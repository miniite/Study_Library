---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_blob_storage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Blob Storage by using Azure Data Factory or Azure Synapse Analytics

**Learn page, split into 20 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data to and from Blob storage, and transform data in Blob storage using Azure Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-blob-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use the Copy activity in Azure Data Factory and Azure Synapse pipelines to copy data from and to Azure Blob Storage. It also describes how to use the Data Flow activity to transform data in Azure Blob Storage. To learn more, read the [Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>) and the [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is) introduction articles.

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Azure Blob Storage connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-azure-blob-storage-overview).

>**Tip**
>To learn about a migration scenario for a data lake or a data warehouse, see the article [Migrate data from your data lake or data warehouse to Azure](<../../13_Authoring_Deployment_and_Scenarios/data_migration_guidance_overview.md>).

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Create an Azure Blob Storage linked service using UI](<02_Create_an_Azure_Blob_Storage_linke.md>)
3. [Linked service properties](<03_Linked_service_properties.md>)
4. [Linked service properties - Anonymous authentication](<04_Linked_service_properties_Anonymou.md>)
5. [Linked service properties - Account key authentication](<05_Linked_service_properties_Account.md>)
6. [Linked service properties - Shared access signature authentication](<06_Linked_service_properties_Shared_a.md>)
7. [Linked service properties - Service principal authentication](<07_Linked_service_properties_Service.md>)
8. [Linked service properties - System-assigned managed identity authentication](<08_Linked_service_properties_System_a.md>)
9. [Linked service properties - User-assigned managed identity authentication](<09_Linked_service_properties_User_ass.md>)
10. [Dataset properties](<10_Dataset_properties.md>)
11. [Copy activity properties](<11_Copy_activity_properties.md>)
12. [Copy activity properties - Blob storage as a source type](<12_Copy_activity_properties_Blob_stor.md>)
13. [Copy activity properties - Blob storage as a sink type](<13_Copy_activity_properties_Blob_stor.md>)
14. [Copy activity properties - Folder and file filter examples](<14_Copy_activity_properties_Folder_an.md>)
15. [Copy activity properties - File list examples](<15_Copy_activity_properties_File_list.md>)
16. [Copy activity properties - Some recursive and copyBehavior examples](<16_Copy_activity_properties_Some_recu.md>)
17. [Preserving metadata during copy](<17_Preserving_metadata_during_copy.md>)
18. [Mapping data flow properties](<18_Mapping_data_flow_properties.md>)
19. [Legacy models](<19_Legacy_models.md>)
20. [Change data capture](<20_Change_data_capture.md>)
