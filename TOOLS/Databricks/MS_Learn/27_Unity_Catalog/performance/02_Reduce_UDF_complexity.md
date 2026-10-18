---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/performance/02_Reduce_UDF_complexity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance considerations for row filter and column mask policies - Reduce UDF complexity

[← Performance overview](<01_Performance_overview.md>) · [Approach for targeting principals →](<03_Approach_for_targeting_principals.md>) · section 2/8 of [Performance considerations for row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Performance considerations for ABAC row filter and column mask policies: UDF design, predicate pushdown, lookup tables, Python UDFs, and query plan analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The UDF in an ABAC policy executes for every row (row filters) or every matching column value (column masks) during query execution. The complexity of the UDF directly affects query performance.

**Do:**

- Keep UDFs simple. Favor basic `CASE` statements and simple boolean expressions.
- Reference only target table columns in UDFs as much as possible. This enables [predicate pushdown](#predicate-pushdown).
- If your UDF must reference external tables, keep any external reference small enough to broadcast. Ensure that referenced tables are optimized and partitioned to match the policy's access pattern. For example, partition a policy lookup table by username.
- Avoid multi-level nesting and unnecessary function calls. Use built-in SQL functions as much as possible.

**Avoid:**

- External API calls or lookups to other databases in UDFs. Network calls can introduce additional latency and timeouts.
- Complex subqueries or joins against large tables. These prevent broadcast hash joins and force nested loop joins.
- Heavy regex on large text fields. See [Regex on large text fields](#regex-masking).
- Per-row metadata lookups, for example querying `information_schema`.
