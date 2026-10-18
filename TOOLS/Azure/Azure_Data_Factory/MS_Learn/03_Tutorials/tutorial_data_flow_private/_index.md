---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow_private"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data securely by using mapping data flow

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

If you're new to Azure Data Factory, see [Introduction to Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>).

In this tutorial, you'll use the Data Factory user interface (UI) to create a pipeline that copies and transforms data *from an Azure Data Lake Storage Gen2 source to a Data Lake Storage Gen2 sink (both allowing access to only selected networks)* by using mapping data flow in [Data Factory Managed Virtual Network](<../../12_Security/managed_virtual_network_private_endpoint/_index.md>). You can expand on the configuration pattern in this tutorial when you transform data by using mapping data flow.

In this tutorial, you do the following steps:

> [!div class="checklist"]
>
> * Create a data factory.
> * Create a pipeline with a data flow activity.
> * Build a mapping data flow with four transformations.
> * Test run the pipeline.
> * Monitor a data flow activity.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create a data factory](<02_Create_a_data_factory.md>)
3. [Create an Azure IR in Data Factory Managed Virtual Network](<03_Create_an_Azure_IR_in_Data_Factory.md>)
4. [Create a pipeline with a data flow activity](<04_Create_a_pipeline_with_a_data_flow.md>)
5. [Build transformation logic in the data flow canvas](<05_Build_transformation_logic_in_the.md>)
6. [Run and monitor the data flow](<06_Run_and_monitor_the_data_flow.md>)
