---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_file_storage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from or to Azure Files by using Azure Data Factory

**Learn page, split into 18 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data from Azure Files to supported sink data stores (or) from supported source data stores to Azure Files by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to copy data to and from Azure Files. To learn about Azure Data Factory, read the [introductory article](<../../01_Overview_and_Migration/introduction/_index.md>).

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Azure Files connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-azure-files-overview).

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Create a linked service to Azure Files using UI](<02_Create_a_linked_service_to_Azure_F.md>)
3. [Linked service properties](<03_Linked_service_properties.md>)
4. [Linked service properties - Account key authentication](<04_Linked_service_properties_Account.md>)
5. [Linked service properties - Shared access signature authentication](<05_Linked_service_properties_Shared_a.md>)
6. [Linked service properties - System-assigned managed identity authentication](<06_Linked_service_properties_System_a.md>)
7. [Linked service properties - User-assigned managed identity authentication](<07_Linked_service_properties_User_ass.md>)
8. [Linked service properties - Legacy model](<08_Linked_service_properties_Legacy_m.md>)
9. [Dataset properties](<09_Dataset_properties.md>)
10. [Copy activity properties](<10_Copy_activity_properties.md>)
11. [Copy activity properties - Azure Files as source](<11_Copy_activity_properties_Azure_Fil.md>)
12. [Copy activity properties - Azure Files as sink](<12_Copy_activity_properties_Azure_Fil.md>)
13. [Copy activity properties - Folder and file filter examples](<13_Copy_activity_properties_Folder_an.md>)
14. [Copy activity properties - File list examples](<14_Copy_activity_properties_File_list.md>)
15. [Copy activity properties - recursive and copyBehavior examples](<15_Copy_activity_properties_recursive.md>)
16. [Lookup activity properties](<16_Lookup_activity_properties.md>)
17. [Legacy models](<17_Legacy_models.md>)
18. [Related content](<18_Related_content.md>)
