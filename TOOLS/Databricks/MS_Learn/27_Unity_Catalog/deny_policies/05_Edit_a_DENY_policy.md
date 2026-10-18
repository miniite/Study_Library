---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/deny_policies/05_Edit_a_DENY_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC DENY policies (Beta) - Edit a DENY policy

[← Create a DENY policy](<04_Create_a_DENY_policy.md>) · [Show policies →](<06_Show_policies.md>) · section 5/8 of [ABAC DENY policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Azure Databricks Unity Catalog ABAC DENY policies (Beta) explicitly deny the MANAGE ACCESS CONTROL privilege on securable objects based on governed tags, always taking precedence over grants.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Catalog Explorer

Manage DENY policies from the **Policies** tab of the parent catalog or schema they are attached to.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the catalog or schema the policy is attached to.
3. Click the **Policies** tab.
4. Select the policy you want to edit.
5. Update any fields you want to change.
6. Click **Update policy**.

### SQL

To edit a DENY policy with SQL, run `CREATE OR REPLACE POLICY` with the same name and target. See [Create a DENY policy](#create-deny-policy).

### REST API

Unlike `CREATE OR REPLACE POLICY` in SQL, `PATCH` supports partial updates. Use the `update_mask` query parameter to specify which fields to change. Only those fields are updated, and fields absent from the request body are left unchanged.

This example adds `audit_admins` to the principals excluded from the policy:

```bash
curl -X PATCH "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/policies/CATALOG/catalog_a/deny_manage_access_control_sensitive_tables?update_mask=except_principals" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  --data-binary @- << 'EOF'
{
  "except_principals": ["data_admins", "audit_admins"]
}
EOF
```

The value you send replaces the existing list rather than adding to it, so you must include every principal you want to exclude, not just the new ones.

## Delete a DENY policy

### Catalog Explorer

Manage DENY policies from the **Policies** tab of the parent catalog or schema they are attached to.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the catalog or schema the policy is attached to.
3. Click the **Policies** tab.
4. Select the policy.
5. Click **Delete policy**.

### SQL

To delete a DENY policy with SQL, run `DROP POLICY`:

```sql
DROP POLICY deny_manage_access_control_sensitive_tables ON CATALOG catalog_a;
```

### REST API

```bash
curl -X DELETE "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/policies/CATALOG/catalog_a/deny_manage_access_control_sensitive_tables" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```
