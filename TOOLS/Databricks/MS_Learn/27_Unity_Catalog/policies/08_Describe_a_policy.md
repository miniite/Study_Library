---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policies/08_Describe_a_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage row filter and column mask policies - Describe a policy

[← Show policies](<07_Show_policies.md>) · [Query ABAC policy definitions →](<09_Query_ABAC_policy_definitions.md>) · section 8/10 of [Create and manage row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Create, edit, view, and delete ABAC row filter and column mask policies in Unity Catalog using Catalog Explorer, SQL, and REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [`DESCRIBE POLICY`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-policy) to view the details of a specific policy. Requires `READ METADATA` or `MANAGE` on the target securable object, or object ownership.

```sql
{ DESC | DESCRIBE } POLICY policy_name ON { METASTORE | CATALOG | SCHEMA | TABLE } securable_name
```

The result shows the policy's properties as key-value pairs, including name, securable object type, securable object name, principals, conditions, function name, and timestamps.

Example:

```sql
DESCRIBE POLICY hide_eu_customers ON SCHEMA prod.customers;
```

| info\_name | info\_value |
| --- | --- |
| Name | hide\_eu\_customers |
| On Securable Type | SCHEMA |
| On Securable | prod.customers |
| To Principals | us\_analysts |
| For Securable Type | TABLE |
| Match Columns | has\_tag('geo\_region') AS region |
| Policy Type | ROW\_FILTER |
| Function Name | prod.customers.non\_eu\_region |
| Using Columns | region |
