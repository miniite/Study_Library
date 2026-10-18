---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_powershell"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from Azure SQL Database to Azure Blob storage using PowerShell

**Learn page, split into 9 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-powershell)

<!-- explainer:start -->
> **From Microsoft Learn** - In this tutorial, you create an Azure Data Factory pipeline that incrementally copies data from an Azure SQL database to Azure Blob storage.'
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

In this tutorial, you use Azure Data Factory to create a pipeline that loads delta data from a table in Azure SQL Database to Azure Blob storage.

You perform the following steps in this tutorial:

> [!div class="checklist"]
> * Prepare the data store to store the watermark value.
> * Create a data factory.
> * Create linked services.
> * Create source, sink, and watermark datasets.
> * Create a pipeline.
> * Run the pipeline.
> * Monitor the pipeline run.

## Sections (read in order)

1. [Overview](<01_Overview.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Create a data factory](<03_Create_a_data_factory.md>)
4. [Create linked services](<04_Create_linked_services.md>)
5. [Create datasets](<05_Create_datasets.md>)
6. [Create a dataset for a watermark](<06_Create_a_dataset_for_a_watermark.md>)
7. [Create a pipeline](<07_Create_a_pipeline.md>)
8. [Run the pipeline](<08_Run_the_pipeline.md>)
9. [Review the results](<09_Review_the_results.md>)
