---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_overview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from a source data store to a destination data store

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - These tutorials show you how to incrementally copy data from a source data store to a destination data store. The first one copies data from one table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-overview](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> Looking for an easy way to move data? [Copy job](https://learn.microsoft.com/en-us/fabric/data-factory/what-is-copy-job) in Microsoft Fabric provides a simple, scalable way to load data without building a pipeline. [Learn how to create one](https://learn.microsoft.com/en-us/fabric/data-factory/create-copy-job).

In a data integration solution, incrementally (or delta) loading data after an initial full data load is a widely used scenario. The tutorials in this section show you different ways of loading data incrementally by using Azure Data Factory.

## Delta data loading from database by using a watermark
In this case, you define a watermark in your source database. A watermark is a column that has the last updated time stamp or an incrementing key. The delta loading solution loads the changed data between an old watermark and a new watermark. The workflow for this approach is depicted in the following diagram: 

![Workflow for using a watermark](<../_media/workflow_using_watermark_db9665.png>)

For step-by-step instructions, see the following tutorials: 
- [Incrementally copy data from one table in Azure SQL Database to Azure Blob storage](<tutorial_incremental_copy_powershell/_index.md>)
- [Incrementally copy data from multiple tables in a SQL Server instance to Azure SQL Database](<tutorial_incremental_copy_multiple_tables_pow/_index.md>)

For templates, see the following:
- [Delta copy with control table](<../13_Authoring_Deployment_and_Scenarios/solution_template_delta_copy_with_control_tab/_index.md>)

## Delta data loading from SQL DB by using the Change Tracking technology
Change Tracking technology is a lightweight solution in SQL Server and Azure SQL Database that provides an efficient change tracking mechanism for applications. It enables an application to easily identify data that was inserted, updated, or deleted.

The workflow for this approach is depicted in the following diagram:

![Workflow for using Change Tracking](<../_media/workflow_using_change_tracking_313501.png>)

For step-by-step instructions, see the following tutorial: <br/>
- [Incrementally copy data from Azure SQL Database to Azure Blob storage by using Change Tracking technology](<tutorial_incremental_copy_change_track_33a843/_index.md>)

## Loading new and changed files only by using LastModifiedDate
You can copy the new and changed files only by using LastModifiedDate to the destination store. ADF will scan all the files from the source store, apply the file filter by their LastModifiedDate, and only copy the new and updated file since last time to the destination store. If you let ADF scan huge amounts of files but you only copy a few files to the destination, this will still take a long time because of the file scanning process.

For step-by-step instructions, see the following tutorial: <br/>
- [Incrementally copy new and changed files based on LastModifiedDate from Azure Blob storage to Azure Blob storage](<tutorial_incremental_copy_lastmodified_copy_d/_index.md>)

For templates, see the following:
- [Copy new files by LastModifiedDate](https://learn.microsoft.com/en-us/azure/data-factory/solution-template-copy-new-files-lastmodifieddate)

## Loading new files only by using time partitioned folder or file name
You can copy new files only, where files or folders has already been time partitioned with timeslice information as part of the file or folder name (for example, /yyyy/mm/dd/file.csv). It's the most performant approach for incrementally loading new files.

For step-by-step instructions, see the following tutorial: <br/>
- [Incrementally copy new files based on time partitioned folder or file name from Azure Blob storage to Azure Blob storage](<tutorial_incremental_copy_partitioned_file_na/_index.md>)

## Related content
Advance to the following tutorial: 

> [!div class="nextstepaction"]
>[Incrementally copy data from one table in Azure SQL Database to Azure Blob storage](<tutorial_incremental_copy_powershell/_index.md>)
