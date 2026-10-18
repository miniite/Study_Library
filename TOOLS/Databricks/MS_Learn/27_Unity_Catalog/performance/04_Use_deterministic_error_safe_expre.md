---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/performance/04_Use_deterministic_error_safe_expre"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance considerations for row filter and column mask policies - Use deterministic, error-safe expressions

[← Approach for targeting principals](<03_Approach_for_targeting_principals.md>) · [Keep lookup tables small →](<05_Keep_lookup_tables_small.md>) · section 4/8 of [Performance considerations for row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Performance considerations for ABAC row filter and column mask policies: UDF design, predicate pushdown, lookup tables, Python UDFs, and query plan analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use deterministic expressions that cannot throw errors in policy UDFs and in queries against protected tables.

Non-deterministic functions (functions that return different results for the same input, such as `rand()` or `now()`) limit how the optimizer can handle a query:

- The optimizer can't cache results or apply constant folding.
- The optimizer doesn't move a query filter below a non-deterministic column mask, even a filter that references only unmasked columns. The mask runs on every scanned row, and the filter can't skip files.

Both SQL and Python UDFs support the [`DETERMINISTIC`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-sql-function) keyword in the `CREATE FUNCTION` statement:

- For SQL UDFs, the optimizer derives determinism from the function body automatically, but you can also set it explicitly. A SQL UDF that wraps a deterministic UDF is itself deterministic.
- For Python and Scala UDFs, the optimizer can't inspect the function body, so these UDFs are `NOT DETERMINISTIC` unless you declare them `DETERMINISTIC`. A column mask that wraps one blocks filter pushdown by default. Mark these UDFs `DETERMINISTIC` when they always return the same result for the same arguments.

Some expressions throw errors if the inputs aren't valid, such as ANSI division on a zero denominator. When the SQL compiler detects this possibility, it can't push operations like filters down in the query plan. Doing so could trigger errors that reveal information about values before filtering or masking takes effect. Use error-safe alternatives like `try_divide` instead of `/`, `try_cast` instead of `CAST`, and `try_to_number` instead of `to_number`. These return `NULL` on failure instead of throwing, which lets the optimizer rearrange and fold expressions freely.

## Avoid Python UDFs

Avoid Python UDFs in ABAC policies whenever possible. Python UDFs must be [wrapped in a SQL UDF](<../manually_apply/_index.md>) to be used in policies. They are also generally slower than SQL UDFs because the optimizer cannot inline or optimize them, and the Python function executes for every row in the target table.

If a Python UDF is unavoidable, see [Deterministic, error-safe expressions](#deterministic-expressions) for how to mark it as `DETERMINISTIC` to enable result caching and to let filters on other columns run before the mask.
