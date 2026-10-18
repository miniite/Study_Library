---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/tables/01_Table_visualization_versus_the_res"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table and pivot table visualizations - Table visualization versus the results table + Table configuration

[← overview](<_index.md>) · [Pivot table configuration →](<02_Pivot_table_configuration.md>) · section 1/2 of [Table and pivot table visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Databricks AI/BI dashboards support table and pivot table visualizations with header styles, conditional formatting, hyperlinks, and images
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/tables](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Table visualization versus the results table

A table visualization can be manipulated independently of the original results table that appears under the dataset.
By default, table visualizations appear with all columns hidden. To show or hide columns, click the ![Eye icon](<../../_media/eye_icon_0c05cb_0d91b4.png>) eye icon next to the column name.

![Visible and hidden columns in the visualization editor.](<../../_media/table_columns_9c5c45_580c00.png>)

Use the following settings to control which fields appear in the table, how columns are laid out, and how individual field values are displayed and formatted.

### Choose what to display

To add a field to the table, click the ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon in the **Columns** section of the visualization editor. The fields you add determine how results are presented:

- If all fields are unaggregated, the table displays row-level results.
- If any field is aggregated (for example, a measure or a sum of a quantitative field), results are grouped by the dimension fields in the table.

To reorder columns, click and drag fields up or down.

Click a field to access field-level settings, where you can transform the field's values, configure display options, and apply formatting. See [Field-level settings](#field-level-settings).

### Table layout settings

Access table layout settings from the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to the **Columns** section.

**General** tab:

- **Display row numbers**: Adds a column showing the row number.
- **Freeze columns from left**: Freezes the first N columns so they remain visible during horizontal scrolling.
- **Rows per page**: Specifies the number of items on each page of the table.

**Style** tab:

- **Cell** sub-tab
  — **Banded rows**: Alternates row background colors. When enabled, specify background and font colors for alternating rows.
- **Header** sub-tab:
  - **Header height**: Specifies the header height in pixels. Header text wraps to fill the specified height. Overflow text is truncated.
  - **Default style**: Set font color, background color, and text formatting (bold, italic, underline) for all column headers.

### Field-level settings

Click a field in the visualization editor to access its settings. Settings are organized into the following tabs.

#### Value tab

- **Field**: Choose a field to display.
- **Change type**: Cast the field to a different data type.
- **Transform**: Apply a transform based on the field's data type.
- **Display name**: Specify an alias for the column name.
- **Header tooltip**: Provides a description that appears when users hover over the column header.
- **Use for search**: When enabled, adds a search box above the table for filtering results.

#### Styles tab

- **Alignment**: Choose left, right, or center alignment.
- **Header alignment**: Choose left, right, or center alignment for the column header, independent of the cell alignment. If you don't set it, the header is left-aligned, including for frozen columns.
- **Column width**: Set a pixel value for the column width. Overflow text is truncated.
- **Display type**: Controls how cell values are rendered:
  - **Basic** (default): Renders values as text. Additional formatting options include font colors, font styles, background colors, and conditional coloring.
  - **Image**: Takes a base64-encoded string and renders it as an image. To learn how to encode an image as a URL, see [Image paths and URLs](<../text_widgets.md#add-image>).
  - **HTML**: Takes an HTML string and renders the HTML output. Content is run through an HTML sanitizer before rendering.
  - **JSON**: Renders a JSON object with expand and collapse exploration.

![A table visualization with images.](<../../_media/dashboard_images_4cd0ea_375005.png>)

#### Format tab

Choose between **Auto** and **Custom** formatting:

- **Auto**: Applies default formatting based on the data type.
- **Custom**: Enables additional options depending on the data type:
  - **Numbers**: Currency symbols, abbreviations, decimal places, and significant digits.
  - **Dates and datetimes**: Different combinations of time granularities. See [Date-time types](https://momentjs.com/docs/#/displaying/format/).

#### Actions tab

- **Link**: Specify a custom templated URL. When set, clicking a cell value redirects users to the specified URL. The URL supports `{{@}}` as a placeholder for the cell value. Enter a relative path (for example, `/sql/dashboardsv3/{{@}}`) to append to your Azure Databricks workspace URL, or a fully qualified HTTPS URL (for example, `https://databricks.com/{{@}}`).
- **Tooltip**: Enable a custom formatted tooltip that appears when users hover over a cell.

![A table visualization showing product revenue with a tooltip.](<../../_media/table_tooltip_3b14b6_8d9507.png>)
