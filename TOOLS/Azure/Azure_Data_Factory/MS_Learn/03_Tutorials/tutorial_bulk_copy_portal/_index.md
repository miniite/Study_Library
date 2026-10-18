---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_bulk_copy_portal"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables in bulk by using Azure Data Factory in the Azure portal

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy-portal)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Azure Data Factory and Copy Activity to copy data from a source data store to a destination data store in bulk.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> Looking for an easy way to move data? [Copy job](https://learn.microsoft.com/en-us/fabric/data-factory/what-is-copy-job) in Microsoft Fabric provides a simple, scalable way to load data without building a pipeline. [Learn how to create one](https://learn.microsoft.com/en-us/fabric/data-factory/create-copy-job).

This tutorial demonstrates **copying a number of tables from Azure SQL Database to Azure Synapse Analytics**. You can apply the same pattern in other copy scenarios as well. For example, copying tables from SQL Server/Oracle to Azure SQL Database/Azure Synapse Analytics /Azure Blob, copying different paths from Blob to Azure SQL Database tables.

> **Note**
> If you are new to Azure Data Factory, see [Introduction to Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>).

At a high level, this tutorial involves following steps:

> [!div class="checklist"]
> * Create a data factory.
> * Create Azure SQL Database, Azure Synapse Analytics, and Azure Storage linked services.
> * Create Azure SQL Database and Azure Synapse Analytics datasets.
> * Create a pipeline to look up the tables to be copied and another pipeline to perform the actual copy operation. 
> * Start a pipeline run.
> * Monitor the pipeline and activity runs.

This tutorial uses Azure portal. To learn about using other tools/SDKs to create a data factory, see [Quickstarts](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>).

## Sections (read in order)

1. [End-to-end workflow](<01_End_to_end_workflow.md>)
2. [Create a data factory](<02_Create_a_data_factory.md>)
3. [Create linked services](<03_Create_linked_services.md>)
4. [Create datasets](<04_Create_datasets.md>)
5. [Create pipelines](<05_Create_pipelines.md>)
6. [Monitor the pipeline run](<06_Monitor_the_pipeline_run.md>)
