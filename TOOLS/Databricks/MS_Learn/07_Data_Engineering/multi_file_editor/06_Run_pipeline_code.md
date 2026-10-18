---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/06_Run_pipeline_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Run pipeline code

[← Edit pipeline source files](<05_Edit_pipeline_source_files.md>) · [Pipeline graph →](<07_Pipeline_graph.md>) · section 6/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You have four options to run your pipeline code:

1. **Run all source code files in the pipeline**

   Click **Run pipeline** or **Run pipeline with full table refresh** to run all table definitions in all files defined as pipeline source code. For details on refresh types, see [Pipeline refresh semantics](<../updates/02_Pipeline_refresh_semantics.md#pipeline-refresh-semantics>).

   ![Run pipeline](<../../_media/dlt_multi_file_editor_run_pipeline_c3188_b90ef7.png>)

   You can also click **Dry run** to validate the pipeline without updating any data.
2. **Run the code in a single file**

   Click **Run file** or **Run file with full table refresh** to run all table definitions in the current file. Other files in the pipeline are not evaluated.

   ![Run file](<../../_media/dlt_multi_file_editor_run_file_b1eb2a_82fc08.png>)

   This option is useful for debugging when quickly editing and iterating on a file. There are side effects when only running the code in a single file.

   - When other files are not evaluated, errors in those files are not found.
   - Tables materialized in other files use the most recent materialization of the table, even if there is more recent source data.
   - You could run into errors if a referenced table has not yet been materialized.
   - The pipeline graph may be incorrect or disjointed for tables in other files that have not been materialized. Azure Databricks does a best effort to keep the graph correct, but does not evaluate other files to do so.

   When you are finished debugging and editing a file, Databricks recommends running all source code files in the pipeline to verify that the pipeline works end-to-end before putting the pipeline in production.
3. **Run the code for a single table**

   Next to the definition of a table in the source code file, click the **Run table icon** ![Run Table Icon](<../../_media/refreshplayicon_47f93f_418851.svg>) and then choose either **Refresh table** or **Full refresh table** from the drop-down. Running the code for a single table has similar side-effects as running the code in a single file.

   ![Run table](<../../_media/dlt_multi_file_editor_run_table_bf324f_2c202d.png>)

   Note

   Running the code for a single table is available for streaming tables and materialized views. Sinks and views are not supported.
4. **Run the code for a set of tables**

   You can select tables from the pipeline graph to create a list of tables to run. Hover over the table in the pipeline graph, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>), and choose **Select table for refresh**. After you have chosen the tables to refresh, choose either the **Run** or **Run with full refresh** option from the bottom of the pipeline graph.

   ![Run selected tables](<../../_media/run_selected_tables_af2e1d_2dbc3c.png>)
5. **Run selected code**

   Highlight SQL code and click **Run selected code** to quickly inspect outputs without materializing the data. Outputs are displayed in the **Query Results** tab in the bottom panel.
