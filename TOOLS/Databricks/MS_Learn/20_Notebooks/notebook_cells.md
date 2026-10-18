---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_cells"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-cells"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Organize Databricks notebook cells

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-cells)

<!-- explainer:start -->
> **From Microsoft Learn** - Organize Databricks notebook cells with titles, a table of contents, collapsible headings, and display options like side-by-side code and results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-cells](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-cells); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks notebooks offer several ways to organize cells: add titles, generate a table of contents, collapse cells under Markdown headings, and choose how code and results display.

For information on how to format your code cells, see [Format code cells](<notebooks_code/_index.md>).

## Notebook table of contents

To display an automatically generated table of contents, click the icon at the upper left of the notebook (between the left sidebar and the topmost cell). The table of contents is generated from the Markdown headings used in the notebook. Cells with titles also appear in the table of contents.

![Open TOC](<../_media/open_toc_with_cursor_fdf1a6_fff506.png>)

## Add a cell title

Tip

Tell [Genie Code](<../11_Genie/genie_code.md>) to do this for you:

```
Add descriptive titles for each cell in this notebook.
```

To add a title to a cell, do one of the following:

- Click the cell number at the center of the top of the cell and enter the title.
- Select **Add title** from the [cell actions menu](<basic_editing/05_Cell_actions.md#cell-actions>).

Cells with titles appear in the [notebook's table of contents](#notebook-toc).

![add cell title](<../_media/add_cell_title_b1f85d_f53806.gif>)

### Promoted cell titles

To make cell titles more visible in the UI, users can turn on **Show promoted cell titles**.

1. In the upper-right corner of any page, click your profile photo, then click **Settings**.
2. Click **Developer** > Enable **Show promoted cell titles**.

## Hide and show cell content

Cell content consists of cell code and the results of running the cell. To hide cell code or results, click the kebab menu ![cell kebab icon](<../_media/kebab_icon_in_cell_05b525_3a3026.png>) in the upper-right of the cell and select **Hide code** or **Hide result**.

You can also select **Collapse cell** to display only the first line of a cell. To expand a collapsed cell, select **Expand cell**.

To show hidden cells, click the show icon: ![show icon](<../_media/show_icon_771966_e004f7.png>).

## Collapsible headings

Cells that appear after cells containing Markdown headings can be collapsed into the heading cell. To expand or collapse cells after cells containing Markdown headings throughout the notebook, select **Collapse all headings** from the **View** menu. The rest of this section describes how to expand or collapse a subset of cells.

### Expand and collapse headings

The image shows a level-two heading **MLflow setup** with the following two cells collapsed into it.

![Collapsed cells](<../_media/headings_new_ui_045eb2_538b03.png>)

To expand and collapse headings, hover your cursor over the Markdown cell. Click the arrow that appears to the left of the cell.

## Cell display options

There are three display options for notebooks. Use the **View** menu to change the display option.

- Standard view: Results are displayed immediately after code cells.
- Results only: Only results are displayed.
- Side-by-side: Code and results cells are displayed side by side.

The icons on the left and right of the cell show available actions. For example, use the grip dots on the upper left of the cell to move a cell up or down ![move cell icon](<../_media/move_cell_icon_504d85_8655a0.png>). To delete a cell, use the trash can icon on the upper right of the cell.

For easier editing, click the focus mode icon ![cell focus icon](<../_media/focus_icon_9ac1bc_61c088.png>) to display the cell at full width. To exit focus mode, click ![exit cell focus icon](<../_media/exit_focus_icon_46e8a0_83a104.png>). You can also enlarge the displayed width of a cell by turning off **View > Centered layout**.

To automatically format all cells in the notebook to industry standard line lengths and spacing, select **Edit > Format notebook**.
