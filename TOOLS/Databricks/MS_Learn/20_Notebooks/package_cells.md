---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/package_cells"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/package-cells"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package cells in Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/package-cells)

<!-- explainer:start -->
> **From Microsoft Learn** - Define classes in package cells so your custom Scala classes and objects work reliably in Apache Spark and across Databricks notebook sessions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/package-cells](https://learn.microsoft.com/en-us/azure/databricks/notebooks/package-cells); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use custom Scala classes and objects defined within notebooks reliably in Spark and across notebook sessions, you must define classes in package cells. A *package cell* is a cell that is compiled when it is run. A package cell has no visibility with respect to the rest of the notebook. You can think of it as a separate Scala file. Only `class` and `object` definitions can go in a package cell. You cannot have any values, variables, or function definitions.

The following notebook shows what can happen if you do not use package cells and provides some examples, caveats, and best practices.

## Notebook example: package cells

The following notebook shows an example of how to package cells.

#### Package Cells notebook

[Get notebook](https://docs.databricks.com/notebooks/source/package-cells.html)
