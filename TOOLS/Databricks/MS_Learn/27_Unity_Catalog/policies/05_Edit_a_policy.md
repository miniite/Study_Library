---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policies/05_Edit_a_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage row filter and column mask policies - Edit a policy

[← Requirements + Create a policy - Python SDK](<04_Requirements_Create_a_policy_Pytho.md>) · [Delete a policy →](<06_Delete_a_policy.md>) · section 5/10 of [Create and manage row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Create, edit, view, and delete ABAC row filter and column mask policies in Unity Catalog using Catalog Explorer, SQL, and REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the object the policy is attached to.
3. Click the **Policies** tab.
4. Select the policy you want to edit.
5. Update any fields you want to change. You can modify the description, principals, policy type, conditions, and function input mappings. The policy name and the securable object where the policy is applied cannot be edited. For field descriptions, see [Create a policy](#create-policy).
6. Click **Update policy**.

### SQL

[`CREATE OR REPLACE POLICY`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-policy) replaces the entire policy definition. Specify all clauses, not just the fields you want to change. The replacement policy must have the same name and be on the same securable object.

```sql
CREATE OR REPLACE POLICY mask_ssn
ON SCHEMA prod.customers
COLUMN MASK ssn_to_last_nr
TO us_analysts EXCEPT admins, compliance_team
FOR TABLES
MATCH COLUMNS has_tag_value('pii', 'ssn') AS ssn
ON COLUMN ssn
USING COLUMNS (4);
```

### Python SDK

Unlike `CREATE OR REPLACE POLICY` in SQL, `update_policy` supports partial updates. Use the `update_mask` parameter to specify which fields to change. Only those fields are updated. If `update_mask` is `"*"` or empty, all fields in `policy_info` are applied.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.catalog import PolicyInfo

w = WorkspaceClient()

w.policies.update_policy(
    on_securable_type="SCHEMA",
    on_securable_fullname="prod.customers",
    name="mask_ssn",
    policy_info=PolicyInfo(
        except_principals=["admins", "compliance_team"],
    ),
    update_mask="except_principals",
)
```
