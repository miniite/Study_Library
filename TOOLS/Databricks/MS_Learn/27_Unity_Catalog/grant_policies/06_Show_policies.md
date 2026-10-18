---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/grant_policies/06_Show_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC GRANT policies - Show policies

[← Edit a GRANT policy](<05_Edit_a_GRANT_policy.md>) · [Describe a policy →](<07_Describe_a_policy.md>) · section 6/9 of [ABAC GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Azure Databricks Unity Catalog ABAC GRANT policies dynamically grant privileges on supported securable types based on governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [`SHOW POLICIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-policies) to list the policies defined on a securable object. Use `SHOW EFFECTIVE POLICIES` to also include policies inherited from parent scopes, such as catalog-level policies that affect a schema.

```sql
SHOW [EFFECTIVE] POLICIES ON { METASTORE | CATALOG | SCHEMA } securable_name
```

The result includes the policy name, policy type, the catalog and schema of the securable each policy is defined on, and that securable's type and full name. GRANT policies are returned with policy type `GRANT` alongside any row filter, column mask, and DENY policies attached at the same scope. The `Table` column is populated only when a policy is defined on a table. This applies to row filter and column mask policies. For GRANT and DENY policies, the `Table` column is `NULL`.

Example:

```sql
SHOW EFFECTIVE POLICIES ON SCHEMA system.ai;
```

```text
Policy Name                        Policy Type  Catalog  Schema  Table  Comment                                       on_securable_type  on_securable_fullname
---------------------------------  -----------  -------  ------  -----  --------------------------------------------  -----------------  ---------------------
grant_anthropic_foundation_models  GRANT        system   ai      NULL   Grant EXECUTE on Anthropic foundation models  SCHEMA             system.ai
```
