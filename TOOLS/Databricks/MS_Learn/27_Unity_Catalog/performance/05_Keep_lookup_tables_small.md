---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/performance/05_Keep_lookup_tables_small"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance considerations for row filter and column mask policies - Keep lookup tables small

[← Use deterministic, error-safe expressions](<04_Use_deterministic_error_safe_expre.md>) · [Understand predicate pushdown on protected tables →](<06_Understand_predicate_pushdown_on_p.md>) · section 5/8 of [Performance considerations for row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Performance considerations for ABAC row filter and column mask policies: UDF design, predicate pushdown, lookup tables, Python UDFs, and query plan analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A common pattern is to check access rights against a small lookup table (for example, a table that maps users to allowed priority levels). If the lookup table is significantly smaller than the target table, the optimizer converts the subquery into a broadcast hash join. The lookup table is copied to each executor and stored in memory as a hashmap, which enables fast filtering during the table scan. For a code example, see [Lookup tables in ABAC policy UDFs](<../common_patterns/_index.md>).

- If the lookup table is large, the optimizer falls back to a shuffle join, which is slower.
- If the lookup predicate is complex (not a simple equality check), broadcast join may also become ineligible.
- Even with broadcast hash join, each row still incurs the cost of a hash table lookup during execution.
