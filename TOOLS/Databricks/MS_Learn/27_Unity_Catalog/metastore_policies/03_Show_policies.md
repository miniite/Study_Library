---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/metastore_policies/03_Show_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metastore-level ABAC policies (Beta) - Show policies

[← Create a metastore-level policy](<02_Create_a_metastore_level_policy.md>) · [Policy quotas →](<04_Policy_quotas.md>) · section 3/5 of [Metastore-level ABAC policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Attach ABAC policies at the metastore level in Unity Catalog (Beta) so a single row filter, column mask, GRANT, or DENY policy applies across every catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [`SHOW POLICIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-policies) to list the policies defined on a securable object. Use `SHOW EFFECTIVE POLICIES` to also include policies inherited from parent scopes, such as metastore-level policies that affect a catalog.

```sql
SHOW [EFFECTIVE] POLICIES ON METASTORE
```

The result includes the policy name, policy type, the catalog and schema of the securable each policy is defined on, and that securable's type and full name. Metastore-level policies are returned with `on_securable_type` set to `METASTORE` and `on_securable_fullname` set to the metastore name. The `Table` column is populated only when a policy is defined on a table.

Example:

```sql
SHOW POLICIES ON METASTORE;
```

```text
Policy Name     Policy Type  Catalog  Schema  Table  Comment                                                           on_securable_type  on_securable_fullname
--------------  -----------  -------  ------  -----  ----------------------------------------------------------------  -----------------  ---------------------
ssn_mask        COLUMN_MASK  NULL     NULL    NULL   NULL                                                              METASTORE          my_metastore
managed_access  DENY         NULL     NULL    NULL   Prevent non-admins from managing permissions on sensitive tables  METASTORE          my_metastore
```

## Describe a policy

Use [`DESCRIBE POLICY`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-policy) to view the details of a specific metastore-level policy. Requires `READ METADATA` on the metastore or the metastore admin role.

```sql
{ DESC | DESCRIBE } POLICY policy_name ON METASTORE
```

The result shows the policy's properties as key-value pairs, including name, securable object type, securable object name, principals, privileges, and the `WHEN` condition.

## Query policy definitions with Information Schema

To list metastore-level policy definitions, query `SYSTEM.INFORMATION_SCHEMA.ABAC_POLICY_DEFINITIONS` and filter on `on_securable_type`:

```sql
SELECT *
FROM system.information_schema.abac_policy_definitions
WHERE on_securable_type = 'METASTORE';
```

Metastore-level policies return `METASTORE` in `on_securable_type`, with `catalog_name`, `schema_name`, and `securable_name` all `NULL`. For the available columns and additional examples, see [`ABAC_POLICY_DEFINITIONS`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/abac_policy_definitions).
