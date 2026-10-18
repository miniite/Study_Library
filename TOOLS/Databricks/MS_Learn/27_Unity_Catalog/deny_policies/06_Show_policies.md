---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/deny_policies/06_Show_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC DENY policies (Beta) - Show policies

[← Edit a DENY policy](<05_Edit_a_DENY_policy.md>) · [Considerations for data sharing →](<07_Considerations_for_data_sharing.md>) · section 6/8 of [ABAC DENY policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Azure Databricks Unity Catalog ABAC DENY policies (Beta) explicitly deny the MANAGE ACCESS CONTROL privilege on securable objects based on governed tags, always taking precedence over grants.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [`SHOW POLICIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-policies) to list the policies defined on a securable object. Use `SHOW EFFECTIVE POLICIES` to also include policies inherited from parent scopes, such as catalog-level policies that affect a schema.

```sql
SHOW [EFFECTIVE] POLICIES ON { METASTORE | CATALOG | SCHEMA } securable_name
```

The result includes the policy name, policy type, the catalog and schema of the securable each policy is defined on, and that securable's type and full name. DENY policies are returned with policy type `DENY` alongside any row filter, column mask, and GRANT policies attached at the same scope. The `Table` column is populated only when a policy is defined on a table. This applies to row filter and column mask policies. For GRANT and DENY policies, the `Table` column is `NULL`.

Example:

```sql
SHOW EFFECTIVE POLICIES ON CATALOG catalog_a;
```

```text
Policy Name                                  Policy Type  Catalog    Schema  Table  Comment                                                           on_securable_type  on_securable_fullname
-------------------------------------------  -----------  ---------  ------  -----  ----------------------------------------------------------------  -----------------  ---------------------
deny_manage_access_control_sensitive_tables  DENY         catalog_a  NULL    NULL   Prevent non-admins from managing permissions on sensitive tables  CATALOG            catalog_a
```

`SHOW GRANTS` does not reflect DENY policies. See [Limitations](#limitations).

## Describe a policy

Use [`DESCRIBE POLICY`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-policy) to view the details of a specific DENY policy. Requires `READ METADATA` or `MANAGE` on the target securable object, or object ownership.

```sql
{ DESC | DESCRIBE } POLICY policy_name ON { METASTORE | CATALOG | SCHEMA } securable_name
```

The result shows the policy's properties as key-value pairs, including name, securable object type, securable object name, principals, denied privileges, and the `WHEN` condition.

## Query policy definitions with Information Schema

You can query DENY policy definitions in the current catalog using `INFORMATION_SCHEMA.ABAC_POLICY_DEFINITIONS`:

```sql
SELECT *
FROM information_schema.abac_policy_definitions
WHERE policy_type = 'DENY';
```

For the available columns and additional examples, see [`ABAC_POLICY_DEFINITIONS`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/abac_policy_definitions).

## Policy quotas

| Resource | Limit |
| --- | --- |
| Policies per metastore (all objects) | 10,000 |
| Policies per metastore, attached directly (Beta) | 100 |
| Policies per catalog | 100 |
| Policies per schema | 100 |

GRANT and DENY policies share one combined quota for each object. These quotas are separate from the [quotas for row filter and column mask policies](<../requirements_2c7fc2/01_Compute_requirements.md#policy-quotas>).

## Audit logging

DENY policy create, alter, and drop operations are logged under the same `createPolicy`, `deletePolicy`, `getPolicy`, and `listPolicies` actions as row filter and column mask policies. See [Audit logging](<../policies/10_Audit_logging.md#audit-logging>) for example audit log queries.

## Best practices

- **Use groups in `TO` and `EXCEPT`, not individual users.** Adding or removing users from a group named in a policy changes who the policy applies to, without editing the policy.
- **Always exempt a trusted group from the policy, so you don't accidentally lock everyone out.** This is especially important when a policy applies to the `account users` group. Use the `EXCEPT` clause to name a group that retains the privilege, so that at least one set of principals can still manage access on the affected objects.
- **Attach policies at the smallest scope that covers the targets.** A broader scope brings unrelated securables into the policy's tag-matching, and might deny access where you didn't intend.
