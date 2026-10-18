---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow_delta_lake"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-delta-lake"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data in delta lake using mapping data flows

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-delta-lake)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial provides step-by-step instructions for using data flows to transform and analyze data in delta lake
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-delta-lake](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

If you're new to Azure Data Factory, see [Introduction to Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>).

In this tutorial, you use the data flow canvas to create data flows that allow you to analyze and transform data in Azure Data Lake Storage (ADLS) Gen2 and store it in Delta Lake.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create a data factory](<02_Create_a_data_factory.md>)
3. [Create a pipeline with a data flow activity](<03_Create_a_pipeline_with_a_data_flow.md>)
4. [Build transformation logic in the data flow canvas](<04_Build_transformation_logic_in_the.md>)
