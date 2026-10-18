---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/04_Transformations_Combine"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - Combine

[← Transformations - Aggregate](<03_Transformations_Aggregate.md>) · [Transformations - Unique →](<05_Transformations_Unique.md>) · section 4/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Combines data from multiple tables into a single output by using a set operation.

| Field | Description |
| --- | --- |
| Set operation | Select **Union**, **Intersect**, or **Except**. |
| Merge strategy | Select **Distinct** to exclude duplicate rows from the output, or **All** to keep all rows including duplicates. |
| Union by name | For **Union**, select **Union by name** under **Advanced** to match columns by name instead of position. |
| Allow missing columns | For **Union**, first select **Union by name**, then select **Allow missing columns** to fill columns missing from an input with null values. If this option is off, each input must contain the same set of columns. |
