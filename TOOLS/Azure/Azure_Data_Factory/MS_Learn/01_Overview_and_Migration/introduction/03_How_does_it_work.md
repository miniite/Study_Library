---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/introduction/03_How_does_it_work"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/introduction"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Data Factory? - How does it work?

[← Usage scenarios](<02_Usage_scenarios.md>) · [Top-level concepts →](<04_Top_level_concepts.md>) · section 3/5 of [What is Azure Data Factory?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about Azure Data Factory, a cloud data integration service that orchestrates and automates movement and transformation of data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/introduction](https://learn.microsoft.com/en-us/azure/data-factory/introduction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data Factory contains a series of interconnected systems that provide a complete end-to-end platform for data engineers.

![Shows a top-level architecture diagram of Azure Data Factory.](<../../_media/overview_4a4ae9.svg>)

This visual guide provides a detailed overview of the complete Data Factory architecture:

![A detailed visual guide to the complete system architecture for Azure Data Factory, presented in a single high resolution image.](<../../_media/data_factory_visual_guide_small_b5583e.png>)

To see more detail, select the preceding image to zoom in, or browse to the [high resolution image](<../../_media/data_factory_visual_guide_869c67.png>).
Learn about the [development of this visual guide and the Sketch the Docs project](https://dev.to/azure/a-visual-guide-to-azure-data-factory-53ik).

### Connect and collect

Enterprises have data of various types that are located in disparate sources on-premises, in the cloud, structured, unstructured, and semi-structured, all arriving at different intervals and speeds. 

The first step in building an information production system is to connect to all the required sources of data and processing, such as software-as-a-service (SaaS) services, databases, file shares, and FTP web services. The next step is to move the data as needed to a centralized location for subsequent processing.

Without Data Factory, enterprises must build custom data movement components or write custom services to integrate these data sources and processing. It's expensive and hard to integrate and maintain such systems. In addition, they often lack the enterprise-grade monitoring, alerting, and the controls that a fully managed service can offer.

With Data Factory, you can use the [Copy Activity](<../../05_Connectors_and_Data_Movement/copy_activity_overview/_index.md>) in a data pipeline to move data from both on-premises and cloud source data stores to a centralization data store in the cloud for further analysis. For example, you can collect data in Azure Data Lake Storage and transform the data later by using compute services such as Azure Databricks or mapping data flows. You can also collect data in Azure Blob storage and transform it later by using an Azure HDInsight Hadoop cluster.

### Transform and enrich
After data is present in a centralized data store in the cloud, process or transform the collected data by using Azure Data Factory mapping data flows. Data flows enable data engineers to build and maintain data transformation graphs that execute on Spark without needing to understand Spark clusters or Spark programming.

If you prefer to code transformations by hand, Azure Data Factory supports external activities for executing your transformations on compute services such as HDInsight Hadoop, Azure Databricks, and Machine Learning.

### CI/CD and publish
[Data Factory offers full support for CI/CD](<../../13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery/_index.md>) of your data pipelines using Azure DevOps and GitHub. This allows you to incrementally develop and deliver your ETL processes before publishing the finished product. After the raw data has been refined into a business-ready consumable form, load the data into Azure Synapse Analytics, Azure SQL Database, Azure Cosmos DB, or whichever analytics engine your business users can point to from their business intelligence tools.
### Monitor
After you build and deploy your data integration pipeline, providing business value from refined data, monitor the scheduled activities and pipelines for success and failure rates. Azure Data Factory has built-in support for pipeline monitoring via Azure Monitor, API, PowerShell, Azure Monitor logs, and health panels on the Azure portal.
