---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_netezza"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-netezza"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Netezza by using Azure Data Factory or Synapse Analytics

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-netezza)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data from Netezza to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-netezza](https://learn.microsoft.com/en-us/azure/data-factory/connector-netezza); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use Copy Activity in Azure Data Factory or Synapse Analytics pipelines to copy data from Netezza. The article builds on [Copy Activity](<../copy_activity_overview/_index.md>), which presents a general overview of Copy Activity.

>**Tip**
>For data migration scenario from Netezza to Azure, learn more from [Migrate data from on-premises Netezza server to Azure](<../../13_Authoring_Deployment_and_Scenarios/data_migration_guidance_netezza_azure_sqldw/_index.md>).

> **Important**
> The Netezza connector version 1.0 is at [removal stage](<../connector_release_stages_and_timelines.md>). You are recommended to [upgrade the Netezza connector](#differences-between-netezza-version-20-and-version-10) from version 1.0 to 2.0.

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Create a linked service to Netezza using UI](<03_Create_a_linked_service_to_Netezza.md>)
4. [Linked service properties](<04_Linked_service_properties.md>)
5. [Dataset properties](<05_Dataset_properties.md>)
6. [Copy Activity properties](<06_Copy_Activity_properties.md>)
7. [Parallel copy from Netezza](<07_Parallel_copy_from_Netezza.md>)
8. [Data type mapping for Netezza](<08_Data_type_mapping_for_Netezza.md>)
9. [Netezza connector lifecycle and upgrade](<09_Netezza_connector_lifecycle_and_up.md>)
