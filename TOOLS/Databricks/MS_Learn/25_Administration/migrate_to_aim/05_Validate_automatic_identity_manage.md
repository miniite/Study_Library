---
id: "TOOLS/Databricks/MS_Learn/25_Administration/migrate_to_aim/05_Validate_automatic_identity_manage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to automatic identity management with Microsoft Entra ID - Validate automatic identity management

[← Migrate from existing SCIM provisioning](<04_Migrate_from_existing_SCIM_provisi.md>) · [Disable automatic identity management →](<06_Disable_automatic_identity_managem.md>) · section 5/8 of [Migrate to automatic identity management with Microsoft Entra ID](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to migrate your Databricks account from SCIM provisioning to automatic identity management with Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After enabling automatic identity management, verify that it is syncing identities correctly.

### Test by role

Have a representative user from each role run the following tests.

**Account admin**

1. Provision a user from the account console:

   1. Go to **Account console > User Management > Users** and click **Add user**.
   2. Search for a user in Microsoft Entra ID who has not been provisioned in Azure Databricks
   3. Select the user and click **Add user**.
   4. Confirm the user appears in Azure Databricks with a status of **Active**.
2. Provision a group from the account console:

   1. Go to **Account console > User Management > Groups** and click **Add group**.
   2. Search for a group in Microsoft Entra ID that has not been provisioned in Azure Databricks.
   3. Confirm the group appears in Azure Databricks. Group members are provisioned on a just-in-time basis when they log in.
3. Verify workspace access:

   1. Assign the group from the previous step to a workspace.
   2. Have a member of that group authenticate to the workspace.
   3. Confirm that authentication succeeds and that the user is provisioned in Azure Databricks and added to the workspace.

**Workspace admin**

1. Provision a user from the workspace:

   1. Go to **Settings > Identity and Access > Manage users** and click **Add user**.
   2. Search for a user in Microsoft Entra ID who has not been provisioned in Azure Databricks.
   3. Confirm the user appears with a status of **Active**.
2. Provision a group from the workspace:

   1. Open a workspace asset such as a query or dashboard and click **Share**.
   2. Search for a group in Microsoft Entra ID that has not been provisioned in Azure Databricks and share the asset with that group.
   3. Confirm that the group is provisioned in Azure Databricks.
   4. Have members of that group authenticate to the workspace and verify that they can access the shared asset.

### Verify automatic identity management in audit logs

Query the `system.access.audit` table to confirm that automatic identity management is active. A non-zero count for events such as `add`, `addPrincipalToGroup`, `createGroup`, and `updateUser` confirms that identities are being synced.

```sql
SELECT action_name, count(*) AS n
FROM system.access.audit
WHERE request_params.endpoint = 'autoUserCreation'
  AND event_time > current_timestamp() - INTERVAL 2 DAYS
GROUP BY action_name
ORDER BY n DESC;
```

For more information on automatic identity management audit events, see [Audit automatic identity management events](<../automatic_identity_management/09_Audit_automatic_identity_managemen.md#audit-automatic-identity-management-events>).
