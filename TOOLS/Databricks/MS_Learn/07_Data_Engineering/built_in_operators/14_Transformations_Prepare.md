---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/14_Transformations_Prepare"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - Prepare

[← Transformations - Select](<13_Transformations_Select.md>) · [Transformations - Python →](<15_Transformations_Python.md>) · section 14/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Cleans and derives columns by chaining one or more actions on the input data. Click **+ Add action** and select an action. Add as many actions as you need. They apply in order.

| Action | Description |
| --- | --- |
| **Formula** | Create a new column or overwrite an existing column using natural language or a SQL expression. |
| **Change type** | Convert a column to another data type. |
| **Replace value** | Find and replace values in a column. |
| **Fill nulls** | Replace null values with a constant. |
| **Text case** | Change case to lower, upper, or title. |
| **Trim** | Remove whitespace from one or both ends. |
| **Regex replace** | Replace text matching a regex pattern. |
| **Extract** | Extract a substring matching a regex group. |
| **Parse date** | Parse a string into a date or timestamp. |

To remove an action, hover over its row and click ![Dash icon.](<../../_media/dashicon_496ec0_35870f.svg>).

#### Custom columns

The **Formula** action opens the expression editor, where you can create a new column or overwrite an existing column using either natural language or SQL code. The editor has two input boxes and is bidirectional:

- **Description**: Type a natural language description of what you want the column to do. Designer uses Genie to generate the corresponding code expression below.
- **Expression**: If you prefer to write or edit code directly, click the edit expression button. Editing the expression automatically generates a natural language description.

In the expression editor, type `@` to open a menu of the operator's input columns and the built-in SQL functions. Type after `@` to filter the list, then select an entry to insert it: a column inserts its name, and a function inserts its call with the cursor placed inside the parentheses. The same `@` menu is available in the expression editors of other operators, such as custom Filter and Join conditions.
