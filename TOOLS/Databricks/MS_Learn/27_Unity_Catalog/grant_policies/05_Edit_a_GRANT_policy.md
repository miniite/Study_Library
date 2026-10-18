---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/grant_policies/05_Edit_a_GRANT_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC GRANT policies - Edit a GRANT policy

[← Create a GRANT policy](<04_Create_a_GRANT_policy.md>) · [Show policies →](<06_Show_policies.md>) · section 5/9 of [ABAC GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Azure Databricks Unity Catalog ABAC GRANT policies dynamically grant privileges on supported securable types based on governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Catalog Explorer

Manage GRANT policies from the **Policies** tab of the parent catalog or schema they are attached to.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the catalog or schema the policy is attached to.
3. Click the **Policies** tab.
4. Select the policy you want to edit.
5. Update any fields you want to change.
6. Click **Update policy**.

### SQL

To edit a GRANT policy with SQL, run `CREATE OR REPLACE POLICY` with the same name and target. See [Create a GRANT policy](#create-grant-policy).

### REST API

Unlike `CREATE OR REPLACE POLICY` in SQL, `PATCH` supports partial updates. Use the `update_mask` query parameter to specify which fields to change. Only those fields are updated, and fields absent from the request body are left unchanged. If you omit `update_mask`, all fields in the request body are updated. If you set `update_mask` to `*`, the request body must also include every required field: `to_principals`, `for_securable_type`, `policy_type`, and `grant.privileges`.

This example adds `interns` to the principals excluded from the policy:

```bash
curl -X PATCH "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/policies/SCHEMA/system.ai/grant_anthropic_foundation_models?update_mask=except_principals" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  --data-binary @- << 'EOF'
{
  "except_principals": ["contractors", "interns"]
}
EOF
```

The value you send replaces the existing list rather than adding to it, so you must include every principal you want to exclude, not just the new ones.

## Delete a GRANT policy

### Catalog Explorer

Manage GRANT policies from the **Policies** tab of the parent catalog or schema they are attached to.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the catalog or schema the policy is attached to.
3. Click the **Policies** tab.
4. Select the policy.
5. Click **Delete policy**.

### SQL

To delete a GRANT policy with SQL, run `DROP POLICY`:

```sql
DROP POLICY grant_anthropic_foundation_models ON SCHEMA system.ai;
```

### REST API

```bash
curl -X DELETE "https://${DATABRICKS_HOST}/api/2.1/unity-catalog/policies/SCHEMA/system.ai/grant_anthropic_foundation_models" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```
