---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/performance/01_Performance_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance considerations for row filter and column mask policies - Performance overview

[← overview](<_index.md>) · [Reduce UDF complexity →](<02_Reduce_UDF_complexity.md>) · section 1/8 of [Performance considerations for row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Performance considerations for ABAC row filter and column mask policies: UDF design, predicate pushdown, lookup tables, Python UDFs, and query plan analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Consideration | Description |
| --- | --- |
| [Reduce UDF complexity](#udf-complexity) | Complex UDF logic can inhibit query performance; simple functions perform better. |
| [Approach for targeting principals](#targeting-principals) | Decide whether to implement principal-based logic in the policy's `TO`/`EXCEPT` clauses or inside the UDF using identity functions. |
| [Use deterministic, error-safe expressions](#deterministic-expressions) | Non-deterministic functions and expressions that can throw errors reduce the optimizer's ability to cache results and reorder operations. |
| [Avoid Python UDFs](#python-udfs) | Use SQL UDFs instead of Python UDFs whenever possible. |
| [Keep lookup tables small](#lookup-tables) | UDFs that reference external tables perform best when those tables are small enough to broadcast. |
| [Understand predicate pushdown on protected tables](#predicate-pushdown) | Queries against protected tables may not benefit from partition pruning or liquid clustering if predicates have side effects. |
| [Reuse column masks where possible](#column-mask-count) | Each distinct mask on a table adds overhead; reusing the same function across columns can reduce it. |
| [Avoid regex masking on large text fields](#regex-masking) | Regex-based masking on serialized documents forces the engine to scan and rewrite the entire payload for every row. |
