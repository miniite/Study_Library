---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer

**Learn page, split into 16 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow Designer includes built-in operators for common data preparation and transformation tasks. Open the operator menu in the side pane on the left to browse operators by category, or use **Search for an operator...** at the top of the pane. Operator search suggests operators based on your intent. For example, typing `average by month` returns the **Aggregate** operator. To configure an operator after you add it to the canvas, double-click it, or hover over it and click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) (**Edit operator**), to open the configuration pane.

![LFD operator menu showing the operator search box and operators grouped by category.](<../../_media/operators_menu_6bbb98_a19300.png>)

Each operator displays an AI-generated description of what it does. The description also acts as an editor for the operator: editing the description reconfigures the operator to match your description.

To learn how to create your own user-defined operators, see [User-defined operators in Lakeflow Designer](<../user_operators/_index.md>).

## Sections (read in order)

1. [Source and output](<01_Source_and_output.md>)
2. [AI Function](<02_AI_Function.md>)
3. [Transformations - Aggregate](<03_Transformations_Aggregate.md>)
4. [Transformations - Combine](<04_Transformations_Combine.md>)
5. [Transformations - Unique](<05_Transformations_Unique.md>)
6. [Transformations - Filter](<06_Transformations_Filter.md>)
7. [Transformations - Guardrails](<07_Transformations_Guardrails.md>)
8. [Transformations - Join](<08_Transformations_Join.md>)
9. [Transformations - Limit](<09_Transformations_Limit.md>)
10. [Transformations - Pivot](<10_Transformations_Pivot.md>)
11. [Transformations - Sort](<11_Transformations_Sort.md>)
12. [Transformations - SQL](<12_Transformations_SQL.md>)
13. [Transformations - Select](<13_Transformations_Select.md>)
14. [Transformations - Prepare](<14_Transformations_Prepare.md>)
15. [Transformations - Python](<15_Transformations_Python.md>)
16. [Organization](<16_Organization.md>)
