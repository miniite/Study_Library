---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management/09_Audit_automatic_identity_managemen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management - Audit automatic identity management events

[← Disable automatic identity management](<08_Disable_automatic_identity_managem.md>) · [Known behaviors and limitations →](<10_Known_behaviors_and_limitations.md>) · section 9/10 of [Automatic identity management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When automatic identity management is enabled, you can use audit logs to track identity operations performed by the automatic identity management process.

### Audit log tags for automatic identity management events

Automatic identity management uses existing audit log events but adds tags to identify operations performed automatically by the identity sync process:

- **endpoint: "autoUserCreation"** - Indicates the event was emitted from the automatic identity management process. This tag appears on user operations (`add`, `activateUser`, `deactivateUser`, `updateUser`), group operations (`createGroup`, `updateGroup`, `removeGroup`), and group membership operations (`addPrincipalToGroup`, `removePrincipalFromGroup`).
- **groupMembershipType: "IdentityProvider"** - Appears on group membership operations (`addPrincipalToGroup`, `removePrincipalFromGroup`) to indicate the group membership was synced from your identity provider.

### Query automatic identity management audit events

You can query the `system.access.audit` table to track automatic identity management operations. For example:

**Track user logins:**

```sql
SELECT
  DISTINCT user_identity.email
FROM
  system.access.audit
WHERE
  action_name = "aadBrowserLogin"
```

**Track users created by automatic identity management:**

```sql
SELECT
  request_params.targetUserName,
  event_time
FROM
  system.access.audit
WHERE
  action_name = "add"
  AND request_params.endpoint = "autoUserCreation"
```

**Track group memberships synced from your identity provider:**

```sql
SELECT
  request_params.targetGroupName,
  request_params.targetUserName,
  event_time
FROM
  system.access.audit
WHERE
  action_name IN ("addPrincipalToGroup", "removePrincipalFromGroup")
  AND request_params.groupMembershipType = "IdentityProvider"
```

For more information on the `system.access.audit` table, see [Audit log system table reference](<../audit_logs.md>).
