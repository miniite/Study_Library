---
id: "TOOLS/Databricks/MS_Learn/21_Tables/range_join"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/range-join"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Range join optimization

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/range-join)

<!-- explainer:start -->
> **From Microsoft Learn** - Speed up point in interval and interval overlap joins on Azure Databricks with the range join optimization. Databricks SQL applies it automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/range-join](https://learn.microsoft.com/en-us/azure/databricks/optimizations/range-join); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *range join* joins two tables on a condition that checks whether a value falls within a range, or whether two ranges overlap, instead of checking whether two values are equal. For example, a query that matches each website event to the user session it happened in checks whether the event's timestamp falls between the session's start and end times. A query that finds meetings scheduled at the same time checks whether two time ranges overlap. The range join optimization in Databricks Runtime can greatly improve the performance of these queries.

Because of this, a join might compare many pairs of rows that can't match. The range join optimization splits the range of values into *bins* and compares only rows that fall in overlapping bins. See [Bin size](#bin-size).

In Databricks SQL, Azure Databricks automatically optimizes range joins without any manual configuration. You can also manually tune range joins using join hints or session configuration for all compute types.

## Sections (read in order)

1. [Point in interval range join](<01_Point_in_interval_range_join.md>)
2. [Range join optimization](<02_Range_join_optimization.md>)
3. [Enable range join using a range join hint](<03_Enable_range_join_using_a_range_jo.md>)
4. [Choose the bin size](<04_Choose_the_bin_size.md>)
