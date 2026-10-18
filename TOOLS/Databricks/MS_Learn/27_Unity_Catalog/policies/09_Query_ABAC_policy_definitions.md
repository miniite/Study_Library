---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policies/09_Query_ABAC_policy_definitions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage row filter and column mask policies - Query ABAC policy definitions

[← Describe a policy](<08_Describe_a_policy.md>) · [Audit logging →](<10_Audit_logging.md>) · section 9/10 of [Create and manage row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Create, edit, view, and delete ABAC row filter and column mask policies in Unity Catalog using Catalog Explorer, SQL, and REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[`INFORMATION_SCHEMA.ABAC_POLICY_DEFINITIONS`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/abac_policy_definitions) returns ABAC policy definitions in the current catalog. To query policies across catalogs, use `SYSTEM.INFORMATION_SCHEMA.ABAC_POLICY_DEFINITIONS`.

You can use these views to audit your policy inventory at scale, including where policies are attached, which principals they apply to, and what actions each policy takes.

Note

You only see policies when you have `MANAGE` on the securable where the policy is attached.

```sql
-- View all grant policies in a metastore.
SELECT *
FROM system.information_schema.abac_policy_definitions
WHERE policy_type = 'GRANT'
ORDER BY policy_name;
```

```sql
-- List all row filter and column mask policies in a catalog.
SELECT *
FROM <catalog-name>.information_schema.abac_policy_definitions
WHERE policy_type IN ('ROW_FILTER', 'COLUMN_MASK')
ORDER BY policy_type, policy_name;
```
