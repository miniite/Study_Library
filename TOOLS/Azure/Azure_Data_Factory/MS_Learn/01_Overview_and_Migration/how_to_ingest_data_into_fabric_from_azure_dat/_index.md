---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/how_to_ingest_data_into_fabric_from_azure_dat"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to ingest data into Fabric using the Azure Data Factory Copy activity

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to easily ingest data into Fabric using the Azure Data Factory Copy activity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/how-to-ingest-data-into-fabric-from-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Microsoft Fabric Lakehouse connector in Azure Data Factory (ADF) and Azure Synapse Analytics enables both read and write operations to Microsoft Fabric Lakehouse (both for tables and files). This connector gives you the ability to use your existing ADF and Synapse Pipelines and Mapping Data Flows to interact with Fabric Lakehouses. This article helps you configure Microsoft Fabric to allow service principal authentication and then demonstrates the Lakehouse Connector for both reading and writing to the Fabric Lakehouse.  

For more information on Microsoft Fabric Lakehouse, see [What is a lakehouse?](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)

## Sections (read in order)

1. [Azure Data Factory Lakehouse Connector + Authentication](<01_Azure_Data_Factory_Lakehouse_Conne.md>)
2. [Demo: Set up authentication](<02_Demo_Set_up_authentication.md>)
3. [Demo: Write to a Fabric Lakehouse table with an ADF pipeline](<03_Demo_Write_to_a_Fabric_Lakehouse_t.md>)
4. [Demo: Read from a Fabric Lakehouse table with an ADF pipeline](<04_Demo_Read_from_a_Fabric_Lakehouse.md>)
