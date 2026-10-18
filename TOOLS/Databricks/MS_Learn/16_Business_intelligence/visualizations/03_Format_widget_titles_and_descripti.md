---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/visualizations/03_Format_widget_titles_and_descripti"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard visualizations - Format widget titles and descriptions

[← View the visualization query](<02_View_the_visualization_query.md>) · [Apply chart formatting →](<04_Apply_chart_formatting.md>) · section 3/7 of [Dashboard visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - On AI/BI dashboards, configure chart types, axes, colors, marker and shape encodings, line patterns, number formats, and rich-text titles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Widget titles and descriptions support rich text. You can emphasize key terms, link to a definition, or show a filter's current value in the widget header.

Click a widget's title or description to start editing. A formatting toolbar appears above the widget, and both fields prompt you to type `@` to reference a filter or a field.

![A bar chart widget in edit mode, with the rich text formatting toolbar above it and placeholder text in the title and description fields](<../../_media/rich_widget_title_editor_85fc01_b4c0f8.png>)

### Format text

Use the formatting toolbar to style the title or description in the following ways:

- **Text styling**: Adjust block style, font, font weight, font size, and text color, and apply underline. Choose from 20 open source fonts in the font drop-down menu.
- **Alignment**: Align text to the left, center, or right.
- **Insert links**: Click the link icon to open the link editor. Enter the URL and the link text to display.
- **Insert tables**: Click the table icon to add a table.
- **Clear formatting**: Remove all formatting from the selected text.

You can also type markdown syntax directly. For example, typing `**Revenue**` formats the text as bold. To edit the underlying markdown, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu > **Show markdown**. For details about basic markdown syntax, see [the Markdown guide](https://www.markdownguide.org/cheat-sheet/#basic-syntax).

Formatting also applies to filter and field references. A reference picks up the formatting of the surrounding text. You can bold, color, or resize a referenced value to make it stand out in the widget header. For example, if you bold **Total revenue:** together with the field reference next to it, viewers see the resolved value in bold. A reference to a deleted filter or field keeps its **(removed)** indicator color, but still picks up other formatting, such as bold or italic.

Text widgets use the same editor. See [Text widgets](<../text_widgets.md>).

Note

You can't insert images into a widget title or description. Images are supported in text widgets. See [Image paths and URLs](<../text_widgets.md#add-image>).

### Reference a filter or a field

You can reference a filter or a field in a widget title or description so that the header responds to the dashboard's filters and cross-filter selections. A filter reference reflects the viewer's current selection. A field reference shows a live, aggregated metric.

For example:

- To reference a filter, type `Sales for @region` and select the `region` filter. The title reads `Sales for West` when a viewer selects **West**, and updates when the selection changes.
- To reference a field, type `Total revenue: @` and select the `revenue` field. The reference resolves to an aggregation, such as `Total revenue: $1.2M`, and updates when a viewer applies a filter or cross-filter.

To add a reference:

1. Click the widget title or description to start editing.
2. Type `@` to open the list of available filters and fields.
3. Continue typing to narrow the list.
4. Select a filter or a field.

![The @ typeahead open in a widget title, listing a dataset and its fields with data-type icons](<../../_media/reference_field_typeahead_c000a6_d293b4.png>)

When you select a field, a default aggregation is applied based on the field type. To change the field, aggregation, or formatting, click the reference to open a configuration popover:

- On the **Value** tab, change the field or select a different aggregation function. The available functions depend on the field type. For numeric fields, they include SUM, AVG, MEDIAN, MIN, MAX, COUNT, COUNT DISTINCT, VAR, STD, PERCENTILE, FIRST, and LAST.
- On the **Format** tab, set number or date formatting, including the number type, abbreviation, precision, group separator, and negative sign. For details about number formatting, see [Format numeric values](#number-formatting). The **Format** tab isn't shown for text fields.

![The field reference configuration popover on the Value tab, showing the field selector and the aggregation options](<../../_media/reference_field_popover_3e1a25_2b7df2.png>)

A field reference can target any dataset on the dashboard, not only the widget's own dataset, and a single title or description can reference multiple fields.

References have the following limitations:

- Filter and parameter widgets can't reference other filters. This prevents circular references between filters.
- Field references are available in visualization widget titles and descriptions only. They aren't available on control widgets, such as filter and parameter widgets.
- A field reference targets a field from a single dataset. Cross-dataset measures aren't supported. Dashboards that use a semantic model are supported.
- If a referenced field is renamed or removed, the reference shows `(removed)`.

To learn about referencing parameters in text widgets, see [Use parameters in text widgets](<../parameters/_index.md>).

### Where formatting isn't applied

The following places show the title as plain text, with formatting removed. Don't rely on formatting to convey meaning in a title that appears in these places:

- Chart titles and visualization references that Genie displays, including in the chat window, in Genie Agents, and in Genie One
- The widget list in the dashboard editor
- Dashboard subscription attachments
- Filter tooltips
- The file name of a downloaded data export

### Other formatting behavior

Formatting also behaves differently in the following cases.

Downloading a widget as an image preserves text styling.

When a widget is only one row tall and shows its title, the description appears in a tooltip behind an information icon instead of next to the title. To show the description inline, make the widget taller or hide the title.
