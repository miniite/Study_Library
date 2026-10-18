---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/basic_modeling/03_Fields"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model metric views - Fields

[← Define a source](<02_Define_a_source.md>) · [Measures →](<04_Measures.md>) · section 3/6 of [Model metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Define the core components of a Unity Catalog metric view: sources, fields, measures, filters, and joins, so every user reports the same value for each KPI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/basic-modeling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Fields, also called dimensions, are metric view columns that you can use in `SELECT`, `WHERE`, and `GROUP BY` clauses at query time. A field can be a categorical column, such as region or status, or an unaggregated numeric column, such as price or quantity, that you can aggregate at query time. Each field expression must return a scalar value. It can reference columns from the source data or fields defined earlier in the metric view. A field supports the following components:

- `name`: Optional on Databricks Runtime 19 and above. The alias of the column. If omitted, Azure Databricks derives the name from `expr`.
- `expr`: Required. A SQL expression that references the source data or previously defined fields in the metric view.

On Databricks Runtime 19 and above, `expr: source.o_orderstatus` produces the name `o_orderstatus`. See [Derive column names from expressions](<../yaml_reference/_index.md>) for naming rules and requirements.

Warning

String-like metric view fields are always `STRING`, even when the source column is `CHAR` or `VARCHAR`. Because `CHAR(n)` space-padding is lost, comparisons can return different results. For example, `column = 'COLLEGE'` matches a `CHAR(10)` value in the source table (which is space-padded) but not in the metric view field.
