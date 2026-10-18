---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_data_lake_store"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-store"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from Azure Data Lake Storage Gen1 using Azure Data Factory or Azure Synapse Analytics

**Learn page, split into 15 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-store)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data from supported source data stores to Azure Data Lake Store, or from Data Lake Store to supported sink stores, using Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-store](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to copy data to and from Azure Data Lake Storage Gen1. To learn more, read the introductory article for [Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>) or [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is).

>[!Note]
>Azure Data Lake Storage Gen1 was retired on **February 29, 2024**. Please migrate to [Azure Data Lake Storage Gen2 connector](<../connector_azure_data_lake_storage/_index.md>). See this [article](https://azure.microsoft.com/updates/action-required-switch-to-azure-data-lake-storage-gen2-by-29-february-2024/) for the Azure Data Lake Storage Gen1 migration guidance.

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Create a linked service to Azure Data Lake Storage Gen1 using UI](<02_Create_a_linked_service_to_Azure_D.md>)
3. [Linked service properties](<03_Linked_service_properties.md>)
4. [Dataset properties](<04_Dataset_properties.md>)
5. [Copy activity properties](<05_Copy_activity_properties.md>)
6. [Copy activity properties - Azure Data Lake Store as source](<06_Copy_activity_properties_Azure_Dat.md>)
7. [Copy activity properties - Azure Data Lake Store as sink](<07_Copy_activity_properties_Azure_Dat.md>)
8. [Copy activity properties - Name range filter examples](<08_Copy_activity_properties_Name_rang.md>)
9. [Copy activity properties - Folder and file filter examples](<09_Copy_activity_properties_Folder_an.md>)
10. [Copy activity properties - File list examples](<10_Copy_activity_properties_File_list.md>)
11. [Copy activity properties - Examples of behavior of the copy operation](<11_Copy_activity_properties_Examples.md>)
12. [Preserve ACLs to Data Lake Storage Gen2](<12_Preserve_ACLs_to_Data_Lake_Storage.md>)
13. [Mapping data flow properties](<13_Mapping_data_flow_properties.md>)
14. [Legacy models](<14_Legacy_models.md>)
15. [Change data capture (preview)](<15_Change_data_capture_preview.md>)
