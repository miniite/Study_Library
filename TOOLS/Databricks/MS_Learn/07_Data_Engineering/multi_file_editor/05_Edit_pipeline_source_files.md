---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/05_Edit_pipeline_source_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Edit pipeline source files

[← Pipeline asset browser](<04_Pipeline_asset_browser.md>) · [Run pipeline code →](<06_Run_pipeline_code.md>) · section 5/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you open a pipeline source file from the workspace browser, or the pipeline asset browser, it opens in an editor tab in the Lakeflow Pipelines Editor. Opening more files opens separate tabs, allowing you to edit multiple files at once.

Note

Opening a file that isn't associated with a pipeline from the workspace browser will open the editor in a different context (either the general **Workspace** editor or, for SQL files, the **SQL Editor**).

When you open a non-pipeline file from the **All files** tab of the pipeline asset browser, it opens in a new tab in the pipeline context.

Pipeline source code includes multiple files. By default the source files are in the **transformations** folder in the pipeline asset browser. Source code files can be Python (*\*.py*) or SQL (*\*.sql*) files. Your source can include a mix of both Python and SQL files in a single pipeline, and the code in one file can reference a table or view defined in another file.

You can also include markdown (*\*.md*) files in your **tranformations** folder. Markdown files can be used for documentation or notes, but are ignored when running a pipeline update.

The following features are specific to the Lakeflow Pipelines Editor:

![Edit pipeline code](<../../_media/dlt_multi_file_editor_edit_source_file_c_3b22a8.png>)

1. **Connect**: Connect to either serverless or classic compute to run the pipeline. All files associated with the pipeline use the same compute connection, so once you have connected, you don't need to connect for other files in the same pipeline. For more information about compute options, see [Compute configuration options](<../configure_pipeline/02_Compute_configuration_options.md#compute-configuration-options>).

   For non-pipeline files, such as an exploratory notebook, the connect option is available, but applies only to that individual file.
2. **Run file**: Run the code to update the tables defined in this source file. The next section describes different ways to run your pipeline code.
3. **Edit**: Use the ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) Genie Code to edit or add code in the file.
4. **Quick fix**: Use ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) Genie Code to fix errors or act on insights in your code.

The bottom panel also adjusts, based on the current tab. Viewing pipeline information in the bottom panel is always available. Non-pipeline associated files, such as SQL editor files, also show their output in the bottom panel in a separate tab. The following image shows a vertical tab selector to switch the bottom panel between viewing pipeline information or information for the selected notebook.

![Vertical tab selector for exploratory notebook](<../../_media/vertical_tabs_ed5b4c_4b5dd1.png>)
