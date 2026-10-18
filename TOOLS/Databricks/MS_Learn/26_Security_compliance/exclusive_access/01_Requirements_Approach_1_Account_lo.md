---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/exclusive_access/01_Requirements_Approach_1_Account_lo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model exclusive access - Requirements + Approach 1: Account-local access role

[← overview](<_index.md>) · [Approach 2: Access role synced from Microsoft Entra ID →](<02_Approach_2_Access_role_synced_from.md>) · section 1/3 of [Model exclusive access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to model exclusive access in Databricks using role-based access control (RBAC), so users must assume a role to access sensitive data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A Unity Catalog-enabled workspace.
- Account administrator or workspace administrator permissions to create groups and grant Assume.

In this approach, the access role is a Azure Databricks account-local group managed entirely within Azure Databricks. The member group can be any group with permission to assume the access role: typically a group synced from Microsoft Entra ID containing the users allowed to access sensitive data.

![Account-local access role: a Databricks account-local group serves as the access role, with a member group granted Assume permission on it.](<../../_media/exclusive_access_account_local_ea4ed2_a1d9f5.png>)

### Step 1: Create the access role and assign it to your workspace

Create an account-level group with no members to serve as the access role. Databricks recommends using a consistent naming prefix (such as `role-`) to distinguish access roles from regular groups. For example, if your member group for allowed users is `clinical-trial-1-ds`, you might name the access role `role-clinical-trial-1-ds`.

To create the access role:

#### Account console

1. As an account administrator, log in to the account console.
2. In the sidebar, click **User management**.
3. On the **Groups** tab, click **Add group**.
4. Enter a name for the access role. Do not add members.
5. Click **Confirm**.

#### Account Groups API

```bash
databricks api post /api/2.0/account/scim/v2/Groups --json '{
  "displayName": "<access-role-name>"
}'
```

After creating the access role, assign it to the workspaces where it should be available. See [Assign a group to a workspace](<../../25_Administration/manage_groups/_index.md>).

### Step 2: Grant access to data and workspace assets

Grant the access role permissions on your sensitive data and workspace assets using standard Azure Databricks tooling:

- **Unity Catalog securables**: Use `GRANT` statements or the Catalog Explorer to grant UC privileges to the access role.
- **Workspace assets**: Use access control lists (ACLs) to grant the access role permissions on notebooks, jobs, SQL warehouses, and other workspace objects.

For example, to grant the access role permission to read a Unity Catalog table:

```sql
GRANT USE SCHEMA ON <catalog>.<schema> TO `<access-role-name>`;
GRANT SELECT ON TABLE <catalog>.<schema>.<table> TO `<access-role-name>`;
```

### Step 3: Grant Assume permission

Grant the users, service principals, or member groups that should be able to assume this role the **Assume** permission. See [Manage permissions on a group](<../../25_Administration/manage_groups/_index.md>).

### Step 4: Users assume the role

Users who have Assume permission on the access role can assume it. See [Switch roles](<../switch_roles.md>) for the available methods.
