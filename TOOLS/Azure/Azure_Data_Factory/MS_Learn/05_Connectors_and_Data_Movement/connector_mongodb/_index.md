---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_mongodb"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from or to MongoDB by using Azure Data Factory or Synapse Analytics

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data from MongoDB to supported sink data stores, or from supported source data stores to MongoDB, using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb](https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use the Copy Activity in Azure Data Factory and Synapse Analytics pipelines to copy data from and to a MongoDB database. It builds on the [copy activity overview](<../copy_activity_overview/_index.md>) article that presents a general overview of copy activity.

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric MongoDB connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-mongodb-overview).

>**Important**
> The new MongoDB connector provides improved native MongoDB support. If you're using the legacy MongoDB connector in your solution, supported as-is for backward compatibility only, see [MongoDB connector (legacy)](<../connector_mongodb_legacy/_index.md>).
> You can use this connector to copy data from and to an Azure DocumentDB (with MongoDB compatibility).

## Sections (read in order)

1. [Supported capabilities + Prerequisites](<01_Supported_capabilities_Prerequisit.md>)
2. [Create a linked service to MongoDB by using the UI](<02_Create_a_linked_service_to_MongoDB.md>)
3. [Linked service properties](<03_Linked_service_properties.md>)
4. [Dataset properties](<04_Dataset_properties.md>)
5. [Copy activity properties](<05_Copy_activity_properties.md>)
