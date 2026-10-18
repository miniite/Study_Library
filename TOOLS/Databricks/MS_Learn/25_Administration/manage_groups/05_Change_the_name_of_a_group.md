---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_groups/05_Change_the_name_of_a_group"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage groups - Change the name of a group

[← Create and manage the `databricks_pii_access` group](<04_Create_and_manage_the_databricks_p.md>) · [Assign a group to a workspace →](<06_Assign_a_group_to_a_workspace.md>) · section 5/10 of [Manage groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn how admins create and manage Azure Databricks groups. Groups make it easier to assign access to workspaces, data, and other securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins can update the name of groups in using the account console and group managers can update the name of groups using the [Account Groups API](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1). To keep external groups in sync with Microsoft Entra ID, you cannot update the name of an external groups in the account console by default.

### Account console

1. As an account admin, log in to the account console.
2. In the sidebar, click **User management**.
3. On the **Groups** tab, select the group you want to update.
4. Click **Group information**.
5. Under **Name**, update the name.
6. Click **Save**.

### Account Groups API

```bash
curl --netrc -X PATCH \
https://${DATABRICKS_HOST}/api/2.1/accounts/{account_id}/scim/v2/Groups/{id} \
--header 'Content-type: application/scim+json' \
--data @update-group.json \
| jq .
```

`update-group.json`:

```json
{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
  "Operations": [
    {
      "op": "replace",
      "path": "displayName",
      "value": "<updated-name>"
    }
  ]
}
```

For information on how to authenticate to Account Groups API, see [Authorize access to Azure Databricks resources](<../../23_Developers/auth.md>).
