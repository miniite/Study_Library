---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/build_transformation/05_Preview_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a visual data prep in Lakeflow Designer - Preview results

[← Use Genie Code](<04_Use_Genie_Code.md>) · [Write results →](<06_Write_results.md>) · section 5/8 of [Create a visual data prep in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Lakeflow Designer visual data prep: add a data source, chain operators on the canvas, preview results, write to Unity Catalog, and schedule as a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation](https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Select any operator to see the results in the output pane at the bottom of the screen. For most operator types, the input data is on the left and output data is on the right. Operators that produce non-table results, such as plots, HTML, or images, render those outputs directly in the output pane.

Use the view control in the output pane to switch between input and output (the default), input only, or output only. In the combined view, drag the divider to resize the input and output panes.

If the selected operator's run has performance data, click **Performance** in the output pane to open the full query profile.

![LFD output pane below the canvas.](<../../_media/lakeflow_designer_output_pane_554a76_2cd14d.png>)

By default, operators process a limited sample of data, for previews. Use the **Preview** menu in the toolbar to set the default number of input rows to process for previews. Select **First N rows** and enter a row limit, or select **All rows**.

The **Rows scanned** menu in the output pane can be used to override the preview row count for an individual operator.

- **Rows scanned: Inherit**: Uses the default from the **Preview** menu.
- **Rows scanned: Limit**: Processes the first N input rows. Enter the row limit in the field next to the menu.
- **Rows scanned: All rows**: Processes all input rows.

When you generate a preview for all rows, Designer shows the exact output row count beneath the operator on the canvas. For an operator with multiple outputs, hover over the row-count badge to see the count for each output.

Warning

Generating a preview with **Rows scanned: All rows** reruns the operator and its upstream operators with the complete, unbounded dataset and can take a long time.

The **Rows scanned** setting controls preview processing only. Scheduled runs and job runs process the complete dataset.

### Run the full visual data prep

Click **Run all** to run every operator on the canvas against the full dataset in a single action, without previewing each operator individually. Designer runs the entire visual data prep file and updates the results for each operator, then shows each operator's exact output row count beneath it on the canvas.

### Transform data directly in the results table

In addition to adding operators to transform your data, you can prepare your data by acting on it directly in the results table. In-preview edits change the preview sample only and collect as **Pending changes**; they don't alter your data or your workflow until you apply them.

![Editing data directly in the LFD results table: acting on a column stages a pending change that Apply to canvas turns into an operator.](<../../_media/lakeflow_designer_edit_in_preview_1d26d8_9a6c4c.gif>)

The following actions are supported in the data preview:

- **Insert a column**: Select **Insert column**, then enter a name and an expression.
- **Change a column's type**: Select **Change type** and choose the target type.
- **Remove null rows**: Select **Remove nulls** to drop rows where the column is null.
- **Filter rows**: Add one or more filter conditions on the column.
- **Rename a column**: Double-click the column header and enter a new name.
- **Hide, reorder, or remove columns**: Hide or remove a column, or drag column headers to reorder them.
- **Sort rows**: Add a sort direction on the column. Sorting on more columns adds to the sort order.
- **Remove duplicate rows**: Select **Remove duplicates**, then choose the columns to compare.

#### Review and apply pending changes

Staged edits collect in the **Pending changes** pane. Open it to review or remove an edit before you apply it. To change a staged new column, double-click it in the preview and update its name or expression.

To add the staged edits to your workflow, select **Apply to canvas**. Lakeflow Designer adds one operator for each kind of edit, in the order you staged them. Each kind of edit maps to an operator:

| Preview edit | Operator added to the canvas |
| --- | --- |
| Insert a column | [Prepare](<../built_in_operators/_index.md>) |
| Change a column's type | [Prepare](<../built_in_operators/_index.md>) |
| Remove null rows | [Filter](<../built_in_operators/_index.md>) |
| Filter rows | [Filter](<../built_in_operators/_index.md>) |
| Remove, rename, reorder, or hide columns | [Select](<../built_in_operators/_index.md>) |
| Sort rows | [Sort](<../built_in_operators/_index.md>) |
| Remove duplicate rows | [Unique](<../built_in_operators/_index.md>) |

Note

If you switch the preview to process the full dataset while you have pending changes, Lakeflow Designer prompts you to apply them first so your staged edits aren't lost.

### Download results

Use the download control in the output pane to export preview results to a file:

- **Displayed rows**: Download the rows currently shown in the preview, as CSV or Excel.
- **All rows**: Download the full dataset. Available when you have permission to run the workflow. Excel export of all rows requires serverless compute.

Your workspace administrator can turn off downloads.
