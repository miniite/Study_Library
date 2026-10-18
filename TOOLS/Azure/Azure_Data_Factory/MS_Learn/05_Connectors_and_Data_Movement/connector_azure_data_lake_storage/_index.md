---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_data_lake_storage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Data Lake Storage Gen2 using Azure Data Factory or Azure Synapse Analytics

**Learn page, split into 19 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data to and from Azure Data Lake Storage Gen2, and transform data in Azure Data Lake Storage Gen2 using Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Azure Data Lake Storage Gen2 (ADLS Gen2) is a set of capabilities dedicated to big data analytics built into [Azure Blob storage](https://learn.microsoft.com/en-us/azure/data-factory/../storage/blobs/storage-blobs-introduction). You can use it to interface with your data by using both file system and object storage paradigms.

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Azure Data Lake Storage Gen2 connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-azure-data-lake-storage-gen2-overview).

This article outlines how to use Copy Activity to copy data from and to Azure Data Lake Storage Gen2, and use Data Flow to transform data in Azure Data Lake Storage Gen2. To learn more, read the introductory article for [Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>) or [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is).

>**Tip**
>For data lake or data warehouse migration scenario, learn more in [Migrate data from your data lake or data warehouse to Azure](<../../13_Authoring_Deployment_and_Scenarios/data_migration_guidance_overview.md>).

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Create an Azure Data Lake Storage Gen2 linked service using UI](<02_Create_an_Azure_Data_Lake_Storage.md>)
3. [Linked service properties](<03_Linked_service_properties.md>)
4. [Linked service properties - Account key authentication](<04_Linked_service_properties_Account.md>)
5. [Linked service properties - Shared access signature authentication](<05_Linked_service_properties_Shared_a.md>)
6. [Linked service properties - Service principal authentication](<06_Linked_service_properties_Service.md>)
7. [Linked service properties - System-assigned managed identity authentication](<07_Linked_service_properties_System_a.md>)
8. [Linked service properties - User-assigned managed identity authentication](<08_Linked_service_properties_User_ass.md>)
9. [Dataset properties](<09_Dataset_properties.md>)
10. [Copy activity properties](<10_Copy_activity_properties.md>)
11. [Copy activity properties - Azure Data Lake Storage Gen2 as a source type](<11_Copy_activity_properties_Azure_Dat.md>)
12. [Copy activity properties - Azure Data Lake Storage Gen2 as a sink type](<12_Copy_activity_properties_Azure_Dat.md>)
13. [Copy activity properties - Folder and file filter examples](<13_Copy_activity_properties_Folder_an.md>)
14. [Copy activity properties - File list examples](<14_Copy_activity_properties_File_list.md>)
15. [Copy activity properties - Some recursive and copyBehavior examples](<15_Copy_activity_properties_Some_recu.md>)
16. [Preserve metadata during copy](<16_Preserve_metadata_during_copy.md>)
17. [Mapping data flow properties](<17_Mapping_data_flow_properties.md>)
18. [Legacy models](<18_Legacy_models.md>)
19. [Change data capture](<19_Change_data_capture.md>)
