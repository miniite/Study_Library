---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policies/07_Show_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage row filter and column mask policies - Show policies

[← Delete a policy](<06_Delete_a_policy.md>) · [Describe a policy →](<08_Describe_a_policy.md>) · section 7/10 of [Create and manage row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Create, edit, view, and delete ABAC row filter and column mask policies in Unity Catalog using Catalog Explorer, SQL, and REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [`SHOW POLICIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-policies) to list the policies defined on a securable object. Use `SHOW EFFECTIVE POLICIES` to also include policies from parent scopes, such as catalog-level policies that affect a table.

```sql
SHOW [EFFECTIVE] POLICIES ON { METASTORE | CATALOG | SCHEMA | TABLE } securable_name
```

The result includes policy name, policy type, and the catalog, schema, or table where each policy is defined.

Viewing effective policies for a table does not require permissions on the parent catalog or schema. This allows a table admin to see the rules that apply without having read access to sibling tables' policies.

Example:

```sql
SHOW EFFECTIVE POLICIES ON SCHEMA prod.customers;
```

| policy\_name | policy\_type | catalog | schema | comment |
| --- | --- | --- | --- | --- |
| hide\_eu\_customers | ROW FILTER | prod | customers |  |
| mask\_ssn | COLUMN MASK | prod | customers |  |
