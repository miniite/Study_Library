---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_powershell/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from Azure SQL Database to Azure Blob storage using PowerShell - Overview

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/9 of [Incrementally load data from Azure SQL Database to Azure Blob storage using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - In this tutorial, you create an Azure Data Factory pipeline that incrementally copies data from an Azure SQL database to Azure Blob storage.'
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here is the high-level solution diagram:

![Incrementally load data](<../../_media/incrementally_load_310b0d.png>)

Here are the important steps to create this solution:

1. **Select the watermark column**.
    Select one column in the source data store, which can be used to slice the new or updated records for every run. Normally, the data in this selected column (for example, last_modify_time or ID) keeps increasing when rows are created or updated. The maximum value in this column is used as a watermark.

2. **Prepare a data store to store the watermark value**.   
    In this tutorial, you store the watermark value in a SQL database.

3. **Create a pipeline with the following workflow**:

    The pipeline in this solution has the following activities:

    * Create two Lookup activities. Use the first Lookup activity to retrieve the last watermark value. Use the second Lookup activity to retrieve the new watermark value. These watermark values are passed to the Copy activity.
    * Create a Copy activity that copies rows from the source data store with the value of the watermark column greater than the old watermark value and less than or equal to the new watermark value. Then, it copies the delta data from the source data store to Blob storage as a new file.
    * Create a StoredProcedure activity that updates the watermark value for the pipeline that runs next time.

If you don't have an Azure subscription, create a [free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) account before you begin.
