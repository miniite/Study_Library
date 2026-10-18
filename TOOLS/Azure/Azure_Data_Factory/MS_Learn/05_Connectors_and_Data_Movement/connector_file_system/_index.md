---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_file_system"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-file-system"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from a file system by using Azure Data Factory or Azure Synapse Analytics

**Learn page, split into 14 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-file-system)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data from file system to supported sink data stores, or from supported source data stores to file system, using an Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-file-system](https://learn.microsoft.com/en-us/azure/data-factory/connector-file-system); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to copy data to and from file system. To learn more, read the introductory article for [Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>) or [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is).

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Create a file system linked service using UI](<03_Create_a_file_system_linked_servic.md>)
4. [Linked service properties](<04_Linked_service_properties.md>)
5. [Dataset properties](<05_Dataset_properties.md>)
6. [Copy activity properties](<06_Copy_activity_properties.md>)
7. [Copy activity properties - File system as source](<07_Copy_activity_properties_File_syst.md>)
8. [Copy activity properties - File system as sink](<08_Copy_activity_properties_File_syst.md>)
9. [Copy activity properties - Folder and file filter examples](<09_Copy_activity_properties_Folder_an.md>)
10. [Copy activity properties - File list examples](<10_Copy_activity_properties_File_list.md>)
11. [Copy activity properties - recursive and copyBehavior examples](<11_Copy_activity_properties_recursive.md>)
12. [Lookup activity properties](<12_Lookup_activity_properties.md>)
13. [Legacy models](<13_Legacy_models.md>)
14. [Related content](<14_Related_content.md>)
