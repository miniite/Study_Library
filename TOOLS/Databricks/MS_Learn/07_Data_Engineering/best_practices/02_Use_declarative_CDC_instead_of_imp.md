---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/02_Use_declarative_CDC_instead_of_imp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Use declarative CDC instead of imperative MERGE

[← Choose the right dataset type](<01_Choose_the_right_dataset_type.md>) · [Enforce data quality with expectations →](<03_Enforce_data_quality_with_expectat.md>) · section 2/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Implementing change data capture (CDC) with imperative SQL `MERGE` statements requires significant custom code to handle event ordering, deduplication, partial updates, and schema evolution correctly. Each of these concerns must be solved independently, and the resulting code is difficult to maintain and test.

Pipelines provide the `AUTO CDC ... INTO` statement (SQL) and `create_auto_cdc_flow()` function (Python), which handle ordering, deduplication, out-of-order events, and schema evolution declaratively. You describe the shape of the change feed and the target table, and the pipeline handles the rest. `AUTO CDC` supports both SCD Type 1 (overwrite) and SCD Type 2 (history preservation).

For more information, see [Change data capture and snapshots](<../what_is_cdc/_index.md>) and [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>).
