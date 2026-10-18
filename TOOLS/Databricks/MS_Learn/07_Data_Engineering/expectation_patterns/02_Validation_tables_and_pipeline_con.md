---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/expectation_patterns/02_Validation_tables_and_pipeline_con"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/expectation-patterns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expectation recommendations and advanced patterns - Validation tables and pipeline control flow

[← Portable and reusable expectations](<01_Portable_and_reusable_expectations.md>) · [Row count validation →](<03_Row_count_validation.md>) · section 2/7 of [Expectation recommendations and advanced patterns](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Advanced expectation patterns in Lakeflow pipelines: reusable rules, row count and primary key checks, schema evolution, and quarantining invalid records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/expectation-patterns](https://learn.microsoft.com/en-us/azure/databricks/ldp/expectation-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some patterns in this section, such as [row count validation](#row-count-validation) and [primary key uniqueness](#pk-uniqueness-validation), define a separate dataset, a *validation table*, that checks a property across other tables and uses `expect_or_fail` to surface problems. Before you rely on a validation table to gate a pipeline, understand what expectations can and can't control:

- **Expectations enforce data quality, not orchestration.** Within a pipeline, expectations determine which records reach a target dataset: `warn` keeps invalid records and records metrics, `drop` removes them, and `fail` stops the offending flow. The goal is to make sure that only clean data flows through, not to conditionally run or skip other parts of the pipeline.
- **`expect_or_fail` behavior depends on the pipeline's run mode.** In a triggered pipeline, a failed expectation fails and rolls back only that flow's update; other flows in the same pipeline continue to update independently. In a continuous pipeline, a failed expectation stops the flow and all dependent flows. See [Fail on invalid records](<../expectations/_index.md>).
- **A validation table doesn't gate its downstream tables.** Reading a validation table from another dataset doesn't make that dataset wait for the validation result, so a failed validation doesn't prevent downstream tables from updating.

To stop downstream processing when a validation fails, split the validation logic and the downstream work into separate pipelines and orchestrate them with a job, making the downstream pipeline's task depend on the validation pipeline's task. Because a pipeline task fails when its update fails, the downstream task doesn't run unless the validation pipeline succeeds. More generally, when you need conditional execution or complex dependencies, coordinate multiple pipelines with a job instead of building the logic into a single pipeline. See [Run pipelines in a workflow](<../workflows.md>).
