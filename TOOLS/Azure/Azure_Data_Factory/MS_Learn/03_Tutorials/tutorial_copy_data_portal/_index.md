---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_copy_data_portal"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Copy data from Azure Blob storage to a database in Azure SQL Database by using Azure Data Factory

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial provides instructions to create a data factory with a pipeline with a copy activity to copy data from Azure Blob storage to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> Looking for an easy way to move data? [Copy job](https://learn.microsoft.com/en-us/fabric/data-factory/what-is-copy-job) in Microsoft Fabric provides a simple, scalable way to load data without building a pipeline. [Learn how to create one](https://learn.microsoft.com/en-us/fabric/data-factory/create-copy-job).

In this tutorial, you create a data factory by using the Azure Data Factory user interface (UI). The pipeline in this data factory copies data from Azure Blob storage to a database in Azure SQL Database. The configuration pattern in this tutorial applies to copying from a file-based data store to a relational data store. For a list of data stores supported as sources and sinks, see the [supported data stores](<../../05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>) table.

> **Note**
> If you're new to Data Factory, see [Introduction to Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>).

In this tutorial, you perform the following steps:

> [!div class="checklist"]
> * [Create a data factory.](#create-a-data-factory)
> * [Create a pipeline with a copy activity.](#create-a-pipeline)
> * Test run the pipeline.
> * [Trigger the pipeline manually.](#trigger-the-pipeline-manually)
> * [Trigger the pipeline on a schedule.](#trigger-the-pipeline-on-a-schedule)
> * Monitor the pipeline and activity runs.
> * [Disable or delete your scheduled trigger.](#disable-trigger)

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create a data factory](<02_Create_a_data_factory.md>)
3. [Create a pipeline](<03_Create_a_pipeline.md>)
4. [Trigger the pipeline manually](<04_Trigger_the_pipeline_manually.md>)
5. [Trigger the pipeline on a schedule](<05_Trigger_the_pipeline_on_a_schedule.md>)
6. [Related content](<06_Related_content.md>)
