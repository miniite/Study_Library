---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_por"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to a database in Azure SQL Database using the Azure portal

**Learn page, split into 11 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal)

<!-- explainer:start -->
> **From Microsoft Learn** - In this tutorial, you create an Azure data factory with a pipeline that loads delta data from multiple tables in a SQL Server database to a database in Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> Looking for an easy way to move data? [Copy job](https://learn.microsoft.com/en-us/fabric/data-factory/what-is-copy-job) in Microsoft Fabric provides a simple, scalable way to load data without building a pipeline. [Learn how to create one](https://learn.microsoft.com/en-us/fabric/data-factory/create-copy-job).

In this tutorial, you create an Azure Data Factory with a pipeline that loads delta data from multiple tables in a SQL Server database to a database in Azure SQL Database.    

You perform the following steps in this tutorial:

> [!div class="checklist"]
> * Prepare source and destination data stores.
> * Create a data factory.
> * Create a self-hosted integration runtime.
> * Install the integration runtime. 
> * Create linked services. 
> * Create source, sink, and watermark datasets.
> * Create, run, and monitor a pipeline.
> * Review the results.
> * Add or update data in source tables.
> * Rerun and monitor the pipeline.
> * Review the final results.

## Sections (read in order)

1. [Overview](<01_Overview.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Create a data factory](<03_Create_a_data_factory.md>)
4. [Create self-hosted integration runtime](<04_Create_self_hosted_integration_run.md>)
5. [Create linked services](<05_Create_linked_services.md>)
6. [Create datasets](<06_Create_datasets.md>)
7. [Create a pipeline](<07_Create_a_pipeline.md>)
8. [Run the pipeline](<08_Run_the_pipeline.md>)
9. [Review the results](<09_Review_the_results.md>)
10. [Review the final results](<10_Review_the_final_results.md>)
11. [Related content](<11_Related_content.md>)
