---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/tables/02_Pivot_table_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table and pivot table visualizations - Pivot table configuration

[← Table visualization versus the results table + Table configuration](<01_Table_visualization_versus_the_res.md>) · [overview ↑](<_index.md>) · section 2/2 of [Table and pivot table visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Databricks AI/BI dashboards support table and pivot table visualizations with header styles, conditional formatting, hyperlinks, and images
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/tables](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pivot tables aggregate and summarize data across rows and columns. Unlike regular tables, pivot tables let you add dimension fields to either rows or columns to create cross-tabulated views.

Note

Pivot tables support rendering up to 1000 columns x 1000 rows.

### Choose what to display

Add fields to the following encodings to control how data appears in the pivot table:

- **Rows**: Fields display as row headers.
- **Columns**: Fields display as column headers.
- **Values**: Fields display as cell values within the pivot table.

### Value-level settings

Access value-level settings from the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to the **Values** section:

- **Display as**: When multiple value fields are selected, choose whether value subheadings appear as rows or columns.
- **Header height**: Specifies the header height for value column headers.
- **Hide column header**: Turn on to hide the column header in the pivot table. Use this when the column labels aren't needed, such as when the pivot has a single column grouping.

### Table layout settings

Access table layout settings from the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to the **Columns** section:

- **Header height**: Specifies the header height in pixels. Header text wraps to fill the specified height. Overflow text is truncated.
- **Display row numbers**: Adds a column showing the row number.
- **Freeze columns from left**: Freezes the first N columns so they remain visible during horizontal scrolling.
- **Rows per page**: Specifies the number of items on each page.

### Set the default expand level

By default, pivot tables expand all row and column hierarchy levels. When a row or column grouping has more than one field, set a **Default expand level** to control how many levels are expanded when the table first renders. Deeper levels start collapsed, and viewers can expand them.

Set the default expand level separately for rows and columns from the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to the **Rows** or **Columns** section:

- Select a level to expand that many fields, starting from the outermost. For example, level 1 shows only the first field in the grouping.
- Select **All** to expand every level. This is the default.

The **Default expand level** setting isn't available when any value field uses **None** aggregation, because collapsed levels can't display replacement totals.

### Field-level settings

Click a field to access its settings. Available options vary based on whether the field is added as a row, column, or value.

#### Value tab

- **Field**: Choose a field to display.
- **Transform**: Apply a transform based on the field's data type.
- **Display name**: Specify an alias for the column name.
- For fields added as rows or columns:
  - **Display totals**: Enable to compute and render total values for the dimension.
  - **Sort**: Order the pivot table alphabetically, by value, or in a manual order.

#### Styles tab

- For fields added as rows or columns:
  - **Header height**: Set header height in pixels. Header text wraps to fill the height; overflow is truncated.
  - **Header style**: Set the text color, background color, and font of the field's header cells. See [Style pivot table headers](<_index.md>).
- For fields added as values:
  - **Cell height and width**: Text wraps to fit the specified dimensions. Overflow text is truncated.
  - **Alignment**: Choose left, right, or center alignment.
  - **Display type**: Controls how cell values are rendered:
    - **Basic** (default): Renders values as text with options for font colors, font styles, background colors, and conditional coloring.
    - **Color scale**: Applies a continuous color gradient based on cell values. Use **Apply to** to paint the color scale on the cell **Background** (the default) or the **Text**.
    - **Image**: Takes a base64-encoded string and renders it as an image. To learn how to encode an image as a URL, see [Image paths and URLs](<../text_widgets.md#add-image>).
    - **HTML**: Takes an HTML string and renders the HTML output.
    - **JSON**: Renders a JSON object with expand and collapse exploration.

![A pivot table showing product revenue by hour of day with color scale formatting.](<../../_media/pivot_hourly_sales_432b92_c4f99f.png>)

#### Format tab

Choose between **Auto** and **Custom** formatting:

- **Auto**: Applies default formatting based on the data type.
- **Custom**: Enables additional options depending on the data type:
  - **Numbers**: Currency symbols, abbreviations, decimal places, and significant digits.
  - **Dates and datetimes**: Different combinations of time granularities.

#### Actions tab

Applies to fields added as values only.

- **Link**: Specify a custom templated URL to redirect users when they click a cell value.
- **Tooltip**: Enable a custom formatted tooltip on cell hover.

### Style pivot table headers

Set the appearance of pivot table headers separately for each row field, each column field, and each value field. A pivot grouped by region and then store name gives you a separate style for each of those two levels. Use color and weight to show which grouping level a header belongs to.

To style a header:

1. Select a field in the **Rows**, **Columns**, or **Values** section of the visualization editor.
2. Open the **Styles** tab.
3. For a row or column field, use the **Header style** controls. For a value field, switch the style toggle from **Cell** to **Header**.

Each header supports the following:

- **Text color** and **background color**.
- **Font family** and **font size**.
- **Bold**, **italic**, and **underline**.
- **Text case**, to display header text in uppercase or lowercase regardless of how the underlying values are stored.

Any property you leave unset follows the dashboard theme, so a header you never style matches the rest of the dashboard.

By default, total and subtotal cells take the style of the grouping level they summarize, so a grand total under a bold blue row header renders bold and blue too. You can also style total headers and values separately. See [Style pivot table totals](<_index.md>).

Header styling applies to the headers that display your data, such as a region name or a product category, and to value field labels. The row of field names above them keeps the theme appearance. To remove that row, use the **Hide column header** setting described in [Value-level settings](<_index.md>).

Note

Header styles are fixed values, not rules. To vary appearance based on the data itself, apply conditional formatting to value cells instead. Header styles also aren't carried into PDF or image exports, which render headers with the default theme appearance.

### Style pivot table totals

You can style a pivot table's total and subtotal cells separately from the rest of the table. Total headers and total values each take their own style, and by default inherit from the grouping level's header style and the value cells they summarize. Totals also support conditional styling based on a measure, including a measure that isn't shown in the table.

### Sticky headers

Pivot table header values are sticky and remain visible while scrolling through table data. This makes it easier to understand context when viewing large pivot tables.



### Download pivot tables to Excel

When you download a pivot table visualization to Excel, the data is exported in its pivoted format, preserving row headers, column headers, and aggregated values.

To download a pivot table:

1. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the upper-right corner of the pivot table widget.
2. Select **Download as Excel**.

## Conditional formatting with text functions

Table and pivot table visualizations support dynamic text functions for conditional formatting. You can use the following functions to apply formatting based on text patterns:

- **`contains()`**: Applies formatting when a cell contains specific text.
- **`startswith()`**: Applies formatting when a cell starts with specific text.
- **`endswith()`**: Applies formatting when a cell ends with specific text.

To use these functions:

1. Select a column in the table or pivot table visualization.
2. In the **Font conditions** section, define a rule using one of the text functions.
3. Specify the formatting (color, style) to apply when the condition is met.

For example, to highlight all cells containing "Error", use `contains("Error")` in your font condition rule.
