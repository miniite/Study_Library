---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/basic_editing/04_Create_cells"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Basic editing in Databricks notebooks - Create cells

[← Right sidebar actions](<03_Right_sidebar_actions.md>) · [Cell actions →](<05_Cell_actions.md>) · section 4/5 of [Basic editing in Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Edit Databricks notebooks: create and run cells, use keyboard shortcuts and the toolbar, edit side by side, and generate code inline with Genie Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing](https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Notebooks have two types of cells: code and Markdown.

To create a new cell, hover over a cell at the top or bottom and click one of the following:

- **+ Code** to add a code cell.
- **+ Text** to add a Markdown cell.
- **+ Genie Code** to add a code cell with an inline Genie Code prompt. Describe what you want, and Genie Code generates the code in the new cell.

![buttons to create a new cell](<../../_media/create_cell_ab7044_3afa3a.png>)

By default, a code cell assumes the code language of your notebook, specified at the top of the page. If you want to mix languages, you can specify a different language for a cell. See [Set default language](<../notebooks_code/_index.md>).

The contents of Markdown cells are rendered into HTML. For example, this snippet contains markup for a level-one heading:

```md
%md ### Libraries
Import the necessary libraries.
```

Renders as shown:

![rendered Markdown example](<../../_media/rendered_html_cell_097733_5aafdb.png>)
