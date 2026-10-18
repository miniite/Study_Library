---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_outputs/01_Clear_notebook_state_and_outputs_R"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-outputs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook outputs and results - Clear notebook state and outputs + Results table

[← overview](<_index.md>) · [Download results →](<02_Download_results.md>) · section 1/2 of [Notebook outputs and results](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Manage cell outputs in Databricks notebooks: work with results tables, sort and filter data, explore and format columns, and download results as CSV or Excel.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-outputs](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-outputs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Clear notebook state and outputs

To clear the notebook state and outputs, select one of the **Clear** options at the bottom of the **Run** menu.

| Menu option | Description |
| --- | --- |
| Clear all cell outputs | Clears the cell outputs. This is useful if you share the notebook and want to avoid including any results. |
| Clear state | Clears the notebook state, including function and variable definitions, data, and imported libraries. |
| Clear state and outputs | Clears cell outputs and the notebook state. |
| Clear state and run all | Clears the notebook state and starts a new run. |

When a cell is run, results are shown in a results table. With the results table, you can do the following:

- Copy a column or other subset of tabular results data to the clipboard.
- Do a text search over the results table.
- [Sort and filter data](#filter).
- Navigate between table cells using the keyboard arrow keys.
- Select part of a column name or cell value by double-clicking and dragging to select the desired text.
- Use the [column explorer](#column-explorer) to search, show or hide, pin, and rearrange columns.

![Notebook results table](<../../_media/results_table_bf3960_92e7ed.png>)

To view limits on the results table, see [Notebook results table limits](<../notebook_limitations.md#results-table>).

### Select data

To select data in the results table, do any of the following.

- Copy the data or a subset of the data to the clipboard.
- Click a column or row header.
- Click in the upper-left cell of the table to select the entire table.
- Drag your cursor across any set of cells to select them.
- To select multiple columns, hold **Ctrl** (Windows) or **Cmd** (macOS) and click additional column headers. You can then apply actions like copy, filter, format, and pin to all selected columns at once using the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>).

To open a side pane displaying selection information, click ![Sidebar icon.](<../../_media/sidebaricon_4eca48_0d445f.svg>) **Open selection details**. When column headers are selected, profiling statistics are displayed.

![profile from selection details](<../../_media/selection_details_profile_4254d1_2cc71d.png>)

### Copy data to clipboard

To copy the results table in CSV format to the clipboard, click the downward arrow next to the table title tab, then click **Copy results to clipboard**.



Alternatively, click the box in the table's top left to select the full table, and then right-click and select **Copy** from the drop-down menu.

There are several ways to copy selected data:

- Press `Cmd + C` on MacOS or `Ctrl + C` on Windows to copy the results to the clipboard in CSV format.
- Right-click and select **Copy** to copy the results to the clipboard in CSV format.
- Right click and select **Copy as** to copy the selected data in CSV, TSV, or Markdown format.

![Copy selected data to the clipboard.](<../../_media/copy_selected_data_as_d15cae_3f9922.png>)

### Sort results

To sort the results table by the values in a column, hover your cursor over the column name. An icon containing the column name appears at the right of the cell. Click the arrow to sort the column.

![how to sort a column](<../../_media/result_table_sort_1599a6_018ac3.png>)

To sort by multiple columns, hold down the **Shift** key as you click the sort arrow for the columns.

Sorting follows natural sort order by default. To enforce a lexicographical sort order, use `ORDER BY` in SQL or the respective `SORT` functions available in your environment.

### Filter results

Use filters on a results table to take a closer look at the data. Filters applied to result tables also affect visualizations, enabling interactive exploration without modifying the underlying query or dataset. See [Filter a visualization](<../../06_Data_guides/visualizations.md#filter>).

There are several ways to create a filter:

#### Genie Code

**Use natural language prompts with Genie Code**

Create filters using natural language prompts:

1. Click ![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) at the upper-right of the cell results.
2. In the dialog that appears, enter text that describes the filter you want.
3. Click ![Send icon.](<../../_media/sendicon_fa8bcd_b1884e.svg>). Genie Code generates and applies the filter for you.

If you want to create additional filters with Genie Code, click ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) next to the filter(s) to enter another prompt.

See [Filter data with natural language prompts](<../../11_Genie/code_assistant/_index.md>).

#### Filter dialog

**Use the built-in filter dialog**

1. If you don't have Genie Code enabled, click ![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) at the upper-right of the cell results to open the filter dialog. You can also access this dialog by clicking ![add filter button](<../../_media/add_filter_afe42a_d2ffa5.png>).
2. Select the column you want to filter.
3. Select the filter rule you want to apply.
4. Select the value(s) you want to filter.

![filter example](<../../_media/filter_example_27b2f8_59812a.png>)

#### By value

**Filter by a specific value**

1. From the results table, right-click a cell with that value.
2. Select **Filter by this value** from the drop-down menu.

![specific value](<../../_media/filter_value_715c11_818d35.png>)

#### By column

**Filter on a specific column**

1. Hover over the column you want to filter on.
2. Click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>).
3. Click **Filter**.
4. Select the values you want to filter for.

![filter kebab menu](<../../_media/filter_kebab_menu_af7d09_aff7da.png>)

To temporarily turn on or turn off a filter, click the **Enabled/Disabled** button in the dialog.

To delete a filter, click ![Close icon.](<../../_media/closeicon_1b2919_56684f.svg>) next to the filter name ![delete filter X](<../../_media/remove_filter_96c7ed_5b88c0.png>).

#### Apply filters to full dataset

By default, filters are applied only to the results shown in the results table. If the data returned is truncated (for example, when a query returns more than 10,000 rows or the dataset is larger than 2MB), the filter is applied only to the returned rows. A note in the top right of the table indicates that the filter was applied to truncated data.

You can filter the full dataset instead. Click **Truncated data**, then select **Full dataset**. Depending on the size of the dataset, it may take a long time for the filter to apply.

![Apply filters to the full dataset.](<../../_media/filter_full_dataset_c5fd75_07dc6b.png>)

#### Create a query from filtered results

From a filtered results table or visualization in a notebook with SQL as the [default language](<../notebooks_code/_index.md>), you can create a new query with the filters applied. In the top right of the table or visualization, click **Create query**. The query is added as the next cell in the notebook.

The created query applies your filters on top of the original query. This allows you to work with a smaller, more relevant dataset, enabling more efficient data exploration and analysis.



### Explore columns

To facilitate working with tables that have many columns, you can use the column explorer. To open the column explorer, click the column icon (![Column icon.](<../../_media/column_icon_23369f_943b38.svg>)) in the top right of a results table.

The column explorer allows you to:

- **Search for columns**: Type in the search bar to filter the list of columns. Click a column in the explorer to go to it within the results table.
- **Show or hide columns**: Use the checkboxes to control column visibility. The checkbox at the top toggles the visibility of all columns at once. Individual columns can be shown or hidden using the checkboxes next to their names.
- **Pin columns**: Hover over a column name to reveal a pin icon. Click the pin icon to pin the column. Pinned columns remain visible as you scroll horizontally through the results table.
- **Rearrange columns**: Click and hold the drag icon (![Drag icon.](<../../_media/drag_icon_0adb1e_3476f3.svg>)) to the right of a column's name, then drag and drop the column to its new desired position. This reorders the columns in the results table.



### Format columns

Column headers indicate the data type of the column. For example, ![indicator for integer type column](<../../_media/integer_type_column_10703b_babbb9.png>) indicates integer data type. Hover over the indicator to see the data type.

You can format columns in results tables as types like **Currency**, **Percentage**, **URL** and more, with control over decimal places for clearer tables.

Format columns from the kebab menu in the column name.


