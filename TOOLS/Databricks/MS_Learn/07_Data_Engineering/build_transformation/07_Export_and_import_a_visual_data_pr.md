---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/build_transformation/07_Export_and_import_a_visual_data_pr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a visual data prep in Lakeflow Designer - Export and import a visual data prep file

[← Write results](<06_Write_results.md>) · [Additional tips when working in the canvas →](<08_Additional_tips_when_working_in_th.md>) · section 7/8 of [Create a visual data prep in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Lakeflow Designer visual data prep: add a data source, chain operators on the canvas, preview results, write to Unity Catalog, and schedule as a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation](https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Visual data prep files are stored natively in the workspace. You can export them and import them to move them between workspaces or share them.

To export a visual data prep file:

1. Click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) in the top-right corner.
2. Select **File** > **Export**.
3. The file is exported as `<file_name>.designer.ipynb`.

To import from the **Visual data prep** page:

1. Click the drop-down arrow next to **New**, then select **Import file**.
2. To import a `.designer.ipynb` file, select **As visual data prep**, then select the file. Designer opens the imported visual data prep in the editor.
3. To create a visual data prep with Source operators for uploaded files, select **As source**, then upload one or more CSV, JSON, Excel, or PDF files.

To import from the workspace file system:

1. In the workspace file system, click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>).
2. Select **Import**.
3. Select the visual data prep file to import.

To version a visual data prep file with Git and take it to production, see [Move a visual data prep file to production](<../production.md>).

## Rename a visual data prep file

To rename a visual data prep file, click the tab showing its name at the top of the editor, then enter a new name.

## Delete a visual data prep file

To delete a visual data prep file, open the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu for the file and select **Move to trash**.

To delete multiple visual data prep files at once, open **Workspace** from the left navigation, select the files you want to remove, and select **Move to trash** at the top of the list.
