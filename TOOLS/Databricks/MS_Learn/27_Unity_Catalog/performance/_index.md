---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance considerations for row filter and column mask policies

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance)

<!-- explainer:start -->
> **From Microsoft Learn** - Performance considerations for ABAC row filter and column mask policies: UDF design, predicate pushdown, lookup tables, Python UDFs, and query plan analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

These considerations apply to row filter and column mask policies, which execute UDFs at query time. GRANT policies and DENY policies (Beta) are not subject to them. See [ABAC GRANT policies](<../grant_policies/_index.md>) and [ABAC DENY policies (Beta)](<../deny_policies/_index.md>).

Row filter and column mask policies introduce logic that runs at query time, so performance depends on how you design your policies. There's no single right approach for every workload. The best approach depends on your data volume, query patterns, how your users interact with protected tables, and your desired masking or filtering behavior. The following sections cover the most common performance considerations. Use them as a checklist when designing your policies, and [test with representative queries](#test-performance) before deploying to production.

## Sections (read in order)

1. [Performance overview](<01_Performance_overview.md>)
2. [Reduce UDF complexity](<02_Reduce_UDF_complexity.md>)
3. [Approach for targeting principals](<03_Approach_for_targeting_principals.md>)
4. [Use deterministic, error-safe expressions](<04_Use_deterministic_error_safe_expre.md>)
5. [Keep lookup tables small](<05_Keep_lookup_tables_small.md>)
6. [Understand predicate pushdown on protected tables](<06_Understand_predicate_pushdown_on_p.md>)
7. [Avoid regex masking on large text fields](<07_Avoid_regex_masking_on_large_text.md>)
8. [Test UDF performance](<08_Test_UDF_performance.md>)
