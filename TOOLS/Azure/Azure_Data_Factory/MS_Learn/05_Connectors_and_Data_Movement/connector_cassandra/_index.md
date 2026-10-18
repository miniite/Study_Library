---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_cassandra"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-cassandra"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Cassandra using Azure Data Factory or Synapse Analytics

**Learn page, split into 10 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-cassandra)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data from Cassandra to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-cassandra](https://learn.microsoft.com/en-us/azure/data-factory/connector-cassandra); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use the Copy Activity in an Azure Data Factory or Synapse Analytics pipeline to copy data from a Cassandra database. It builds on the [copy activity overview](<../copy_activity_overview/_index.md>) article that presents a general overview of copy activity.

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Cassandra connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-cassandra-overview).

> **Important**
> The Cassandra connector version 1.0 is at [removal stage](<../connector_release_stages_and_timelines.md>). You are recommended to [upgrade the Cassandra connector](#upgrade-the-cassandra-connector) from version 1.0 to 2.0.

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Create a linked service to Cassandra using UI](<03_Create_a_linked_service_to_Cassand.md>)
4. [Linked service properties](<04_Linked_service_properties.md>)
5. [Dataset properties](<05_Dataset_properties.md>)
6. [Copy activity properties](<06_Copy_activity_properties.md>)
7. [Data type mapping for Cassandra](<07_Data_type_mapping_for_Cassandra.md>)
8. [Work with collections when using version 2.0](<08_Work_with_collections_when_using_v.md>)
9. [Work with collections using virtual table when using version 1.0](<09_Work_with_collections_using_virtua.md>)
10. [Differences between Cassandra version 2.0 and version 1.0](<10_Differences_between_Cassandra_vers.md>)
