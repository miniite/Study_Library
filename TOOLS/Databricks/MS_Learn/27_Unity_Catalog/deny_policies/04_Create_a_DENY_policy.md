---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/deny_policies/04_Create_a_DENY_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC DENY policies (Beta) - Create a DENY policy

[← Supported securable types and privileges](<03_Supported_securable_types_and_priv.md>) · [Edit a DENY policy →](<05_Edit_a_DENY_policy.md>) · section 4/8 of [ABAC DENY policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Azure Databricks Unity Catalog ABAC DENY policies (Beta) explicitly deny the MANAGE ACCESS CONTROL privilege on securable objects based on governed tags, always taking precedence over grants.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a DENY policy through the Catalog Explorer UI, with the [`CREATE POLICY`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-policy) SQL statement, or with the REST API.

To create a DENY policy, you must have `MANAGE` on the catalog or schema where the policy is attached, or own that securable object.

### Catalog Explorer

DENY policies must be created from a catalog or schema. The **Deny access** policy type is not available when you start from an individual object such as a table.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the catalog or schema where you want to attach the policy. DENY policies can only be attached at the catalog or schema level.
3. Click the **Policies** tab.
4. Click **New policy**.
5. Under **Policy identification**, enter a **Policy name** and an optional **Description**.
6. Under **Principals and scope**:
   - In **Applied to**, select the principals (users, groups, or service principals) that the policy applies to.
   - In **Except for**, optionally select principals to exclude from the policy.
   - In **Scope**, confirm the catalog or schema where the policy is attached.
7. Under **Policy type**, select **Deny access**.
8. Under **Securable objects**, select the securable type the policy applies to. See [supported types and privileges](#supported-types).
9. Under **Condition**, choose how to scope the policy to securables of the selected type in the catalog or schema:
   - **No condition** applies the policy to all securables of that type under the selected catalog or schema.
   - **Securables matching any of these tags** applies the policy only to securables that carry at least one of the selected governed tags.
   - **Securables matching a custom expression** lets you write a tag-based expression to determine which securables the policy applies to. See [Conditions and built-in functions](<../core_concepts/_index.md>) for the available condition functions.
10. Under **Privileges**, select **MANAGE ACCESS CONTROL**. This is the only privilege DENY policies support.
11. Click **Show code** to review the equivalent SQL statement before saving, then click **Create policy**.

### SQL

The SQL syntax for a DENY policy uses a `DENY ... FOR ... WHEN ...` body in place of `ROW FILTER` or `COLUMN MASK`.

```sql
CREATE [OR REPLACE] POLICY policy_name
ON { METASTORE | CATALOG catalog_name | SCHEMA schema_name }
[COMMENT description]
TO principal [, ...]
[EXCEPT principal [, ...]]
DENY MANAGE ACCESS CONTROL
FOR securable_type
[WHEN condition]
```

Parameters:

- `policy_name`: A name for the policy. Must be unique among all policies defined on the same securable object.
- `ON { METASTORE | CATALOG | SCHEMA }`: The scope where the policy is attached. DENY policies can be attached at the metastore, catalog, or schema level, not at an individual securable object. Use `ON METASTORE` to apply the policy across every catalog in the metastore. `ON METASTORE` takes no name and targets the metastore you are currently operating in. See [Metastore-level ABAC policies (Beta)](<../metastore_policies/_index.md>).
- `TO principal [, ...]`: The users, groups, or service principals the policy applies to.
- `EXCEPT principal [, ...]`: Principals exempt from the policy. Metastore admins are always implicitly exempt and do not need to be listed.
- `DENY MANAGE ACCESS CONTROL`: The privilege to deny. `MANAGE ACCESS CONTROL` is the only supported privilege.
- `FOR securable_type`: The securable type within the scope that the policy applies to. A policy applies to one type. See [supported types and privileges](#supported-types).
- `WHEN condition`: A tag-based boolean expression that determines which securables the policy applies to within scope. Uses built-in functions `has_tag('tag_name')` and `has_tag_value('tag_name', 'tag_value')`. If omitted, defaults to `TRUE` (applies to all securables of the type in scope). See [Conditions and built-in functions](<../core_concepts/_index.md>) for the available condition functions.

For examples, see [DENY policy examples](#deny-policy-examples).

### REST API

This example denies `MANAGE ACCESS CONTROL` on every table tagged `sensitive` in `catalog_a` to all account users, except `data_admins`:

```bash
curl -X POST "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/policies" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  --data-binary @- << 'EOF'
{
  "name": "deny_manage_access_control_sensitive_tables",
  "comment": "Prevent non-admins from managing permissions on sensitive tables",
  "on_securable_type": "CATALOG",
  "on_securable_fullname": "catalog_a",
  "for_securable_type": "TABLE",
  "policy_type": "POLICY_TYPE_DENY",
  "to_principals": ["account users"],
  "except_principals": ["data_admins"],
  "deny": {
    "privileges": ["MANAGE_ACCESS_CONTROL"]
  },
  "when_condition": "has_tag('sensitive')"
}
EOF
```

`name`, `on_securable_type`, `on_securable_fullname`, `for_securable_type`, `policy_type`, `to_principals`, and `deny.privileges` are required. `comment`, `except_principals`, and `when_condition` are optional.

For request and response details, see [Create policy](https://docs.databricks.com/api/uc-abac-policies/v1/create-policy) in the REST API reference.
