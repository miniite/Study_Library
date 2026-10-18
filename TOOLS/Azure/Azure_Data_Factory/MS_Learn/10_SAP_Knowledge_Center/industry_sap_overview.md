---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center/industry_sap_overview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SAP knowledge center overview

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - Overview of the ADF SAP Knowledge Center and ADF SAP IP
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-overview](https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Azure Data Factory and Azure Synapse Analytics pipelines provide a collection of assets to power your SAP workloads. These assets include SAP connectors and templates as well upcoming solution accelerators provided by both Microsoft and partners. The SAP knowledge center is a consolidated location summarizing the available assets along with giving a comparison of when to use which solution.

## SAP connectors

Azure Data Factory and Synapse pipelines support extracting data using the following SAP connectors

- SAP Business Warehouse Open Hub
- SAP Business Warehouse via MDX
- SAP CDC
- SAP Cloud for Customer
- SAP ECC
- SAP HANA
- SAP Table

 For a more detailed breakdown of each SAP connector along with prerequisites, see [SAP connectors](<industry_sap_connectors.md>).

## SAP templates

Azure Data Factory and Synapse pipelines provide templates to help accelerate common patterns by creating pipelines and activities for you that just need to be connected to your SAP data sources.

See [pipeline templates](<../13_Authoring_Deployment_and_Scenarios/solution_templates_introduction.md>) for an overview of pipeline templates.

Templates are offered for the following scenarios
- Incrementally copy from SAP BW to ADLS Gen 2
- Incrementally copy from SAP Table to Blob
- Dynamically copy multiple tables from SAP HANA to ADLS Gen 2

For a summary of the SAP specific templates and how to use them see [SAP templates](<industry_sap_templates.md>).

## SAP whitepaper

To learn about overall support for the SAP data integration scenario, see [SAP data integration whitepaper](https://github.com/Azure/Azure-DataFactory/blob/master/whitepaper/SAP%20Data%20Integration%20using%20Azure%20Data%20Factory.pdf) with detailed introduction on each SAP connector, comparison and guidance.
