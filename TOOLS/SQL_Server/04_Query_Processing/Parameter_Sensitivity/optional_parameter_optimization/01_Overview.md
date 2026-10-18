---
id: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity/optional_parameter_optimization/01_Overview"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optional parameter plan optimization (OPPO) - Overview

[← overview](<_index.md>) · [Terminology and how it works →](<02_Terminology_and_how_it_works.md>) · section 1/5 of [Optional parameter plan optimization (OPPO)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Optional parameter plan optimization improvement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Queries that use optional parameters often include predicates that conditionally apply filters based on whether a parameter value is provided. A common pattern is as follows:

```sql
SELECT column1,
       column2
FROM Table1
WHERE (column1 = @p
       OR @p IS NULL);
```

When `@p IS NOT NULL`, an index seek on `col1` is often the most efficient execution plan. When `@p IS NULL`, the predicate evaluates to `TRUE`, and a scan might be more appropriate. Without OPPO, the SQL Server Database Engine must compile and cache a single execution plan that's valid for both cases. Because a seek-based plan isn't valid when `@p IS NULL`, the optimizer often chooses a conservative scan-based plan for all executions. This choice can result in inefficient plan choices and excessive resource usage for selective executions.

Traditional hinting techniques such as `OPTIMIZE FOR` aren't effective in this scenario, because the plan must remain correct for both parameter states.

OPPO uses the adaptive plan optimization (Multiplan) infrastructure introduced with Parameter Sensitive Plan (PSP) optimization. This infrastructure generates and caches multiple execution plans for a single statement, which allows OPPO to make different assumptions based on the parameter values used in the query.
