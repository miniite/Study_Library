---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/performance/03_Approach_for_targeting_principals"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance considerations for row filter and column mask policies - Approach for targeting principals

[← Reduce UDF complexity](<02_Reduce_UDF_complexity.md>) · [Use deterministic, error-safe expressions →](<04_Use_deterministic_error_safe_expre.md>) · section 3/8 of [Performance considerations for row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Performance considerations for ABAC row filter and column mask policies: UDF design, predicate pushdown, lookup tables, Python UDFs, and query plan analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you write an ABAC policy, you decide where to implement principal-based logic: in the policy's `TO`/`EXCEPT` clauses, in the policy’s `WHEN` clause using [identity attributes](<../../25_Administration/identity_attributes.md>), or inside the UDF using identity functions such as `is_account_group_member()`.

In general, use the policy’s `TO`/`EXCEPT` clauses to define which principals a policy applies to. If you need additional flexibility based on identity properties, you can also use identity attributes in the policy’s `WHEN` clause. This keeps the policy definition simpler and the UDF focused on data transformation, filtering, or masking. The `EXCEPT` clause eliminates the policy entirely for exempt users, which means no UDF execution for those users.

When the conditional logic is too complex for the policy's principal clauses, identity functions inside the UDF are a possible alternative. These functions are resolved once during query analysis, not per row. Multiple calls to identity functions like `is_account_group_member()` with different group arguments result in a single UC API call, so the performance impact is typically minimal.

The following UDF is efficient because it relies only on identity functions, which are resolved once during query analysis:

```sql
CREATE OR REPLACE FUNCTION rowfilter()
RETURNS BOOLEAN
RETURN
  CASE
    WHEN is_account_group_member('auditors') OR is_account_group_member('external-auditors') THEN true
    WHEN is_account_group_member('low-privileged') THEN false
    WHEN session_user() = 'admin@organization.com' THEN true
    ELSE false
  END;
```

In contrast, the following UDF is slower because it encodes privileges in a secondary table, which requires an additional table lookup:

```sql
CREATE OR REPLACE FUNCTION rowfilter()
RETURNS BOOLEAN
RETURN
  CASE WHEN EXISTS(SELECT 1 FROM access_lease WHERE user = session_user()) THEN true
  ELSE false END;
```
