---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/16_Organization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Organization

[← Transformations - Python](<15_Transformations_Python.md>) · [overview ↑](<_index.md>) · section 16/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Note

Adds a note on the canvas so you can document the workflow itself: its purpose, assumptions, caveats, or handoff context for anyone who opens the visual data prep later.

| Field | Description |
| --- | --- |
| Content | Edit note content inline on the canvas with a rich-text editor. You can add headings, text styling, links, images, and tables where plain text isn't enough. Notes don't affect how data flows through operators. |

### Group

Visually groups operators on the canvas without changing how data flows between them, which is helpful when a visual data prep grows large or you want to reflect logical stages.

| Field | Description |
| --- | --- |
| Add to group | Drag one or more operators onto a group to add them to it. |
| Create from selection | Select one or multiple operators, open the shortcut menu (right-click), and select **Create new group** to wrap the selection in a new group. |
| Name | Give the group a descriptive name. |
| Minimize / expand | Click **minimize** or **expand** to show or hide the group's contents on the canvas. |
| Enable / disable | Right-click the group's header and select **Disable** to exclude every operator in the group from runs, or **Enable** to include them again. Disabled operators produce no output rows, so downstream operators receive an empty result until you enable them. You can also enable or disable an individual operator. See [Enable or disable operators](<../build_transformation/_index.md>). |

### Visualization

Creates a visualization from the input data and renders it directly on the canvas. Connect a Visualization operator to any operator that produces tabular data to chart the results without leaving Designer.

To configure the visualization, open the operator and select a **Visualization** type, then map your columns to the chart.

| Field | Description |
| --- | --- |
| Visualization | The chart type to render, such as **Bar**, **Area**, or **Counter**. |

## Additional resources

- [Create a visual data prep in Lakeflow Designer](<../build_transformation/_index.md>)
- [Ingest data into Lakeflow Designer](<../ingest_data.md>)
