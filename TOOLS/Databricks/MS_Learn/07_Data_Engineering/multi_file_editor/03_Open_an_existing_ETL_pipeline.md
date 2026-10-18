---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/03_Open_an_existing_ETL_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Open an existing ETL pipeline

[← Create a new ETL pipeline](<02_Create_a_new_ETL_pipeline.md>) · [Pipeline asset browser →](<04_Pipeline_asset_browser.md>) · section 3/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are multiple ways to open an existing ETL pipeline in the Lakeflow Pipelines Editor:

- Open any source file associated with the pipeline:

  1. Click **Workspace** in the side panel.
  2. Navigate to a folder with source code files for your pipeline.
  3. Click the source code file to open the pipeline in the editor.
- Open a recently edited pipeline:

  - From the editor, you can navigate to other pipelines you have recently edited by clicking the name of the pipeline at the top of the asset browser and choosing another pipeline from the recents list that appears.
  - From outside the editor, from the **Recents** page on the left sidebar, open a pipeline or a file configured as the source code for a pipeline.
- When viewing a pipeline across the product, you can choose to edit the pipeline:

  - In the pipeline monitoring page, click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) **Edit pipeline**.
  - On the **Jobs & Pipelines** page in the left sidebar, click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) to edit the pipeline.
  - When you edit a job and add a pipeline task, you can click the ![open in new tab icon](<../../_media/newwindowicon_94a5fe_ccd33b.svg>) button when you choose a pipeline under **Pipeline**.
- If you are browsing **All files** in the asset browser, and open a source code file from another pipeline, a banner is shown at the top of the editor, prompting you to open that associated pipeline.
