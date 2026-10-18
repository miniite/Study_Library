---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_pow/10_Monitor_the_pipeline"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell - Monitor the pipeline

[← Run the pipeline](<09_Run_the_pipeline.md>) · [Review the results →](<11_Review_the_results.md>) · section 10/13 of [Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/13)** - In this tutorial, you create an Azure Data Factory with a pipeline that loads delta data from multiple tables in a SQL Server database to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Sign in to the [Azure portal](https://portal.azure.com).

2. Select **All services**, search with the keyword *Data factories*, and select **Data factories**.

3. Search for your data factory in the list of data factories, and select it to open the **Data factory** page.

4. On the **Data factory** page, select **Open** on the **Open Azure Data Factory Studio** tile to launch Azure Data Factory in a separate tab.

5. On the Azure Data Factory home page, select **Monitor** on the left side.

    ![Screenshot shows the home page for Azure Data Factory.](<../../_media/get_started_page_monitor_button_fca798.png>)

6. You can see all the pipeline runs and their status. Notice that in the following example, the status of the pipeline run is **Succeeded**. To check parameters passed to the pipeline, select the link in the **Parameters** column. If an error occurred, you see a link in the **Error** column.

    ![Screenshot shows pipeline runs for a data factory including your pipeline.](<../../_media/monitor_pipeline_runs_4_a45856.png>)
7. When you select the link in the **Actions** column, you see all the activity runs for the pipeline.

8. To go back to the **Pipeline Runs** view, select **All Pipeline Runs**.
