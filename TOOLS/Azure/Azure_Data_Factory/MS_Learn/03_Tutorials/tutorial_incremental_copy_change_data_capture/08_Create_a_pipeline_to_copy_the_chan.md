---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_data_capture/08_Create_a_pipeline_to_copy_the_chan"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from Azure SQL Managed Instance to Azure Storage using change data capture (CDC) - Create a pipeline to copy the changed data - Review the results

[← Create a pipeline to copy the changed data - Monitor the incremental copy pipeline](<07_Create_a_pipeline_to_copy_the_chan.md>) · [Related content →](<09_Related_content.md>) · section 8/9 of [Incrementally load data from Azure SQL Managed Instance to Azure Storage using change data capture (CDC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - In this tutorial, you create an Azure Data Factory pipeline that copies delta data incrementally from a table in Azure SQL Managed Instance database to Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You see the second file in the `customers/incremental/YYYY/MM/DD` folder of the `raw` container.

![Output file from incremental copy](<../../_media/incremental_copy_pipeline_run_e39b35.png>)
