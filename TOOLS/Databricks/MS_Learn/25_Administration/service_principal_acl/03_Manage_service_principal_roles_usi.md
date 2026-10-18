---
id: "TOOLS/Databricks/MS_Learn/25_Administration/service_principal_acl/03_Manage_service_principal_roles_usi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Roles for managing service principals - Manage service principal roles using the workspace admin settings page

[← Manage service principal roles using the account console](<02_Manage_service_principal_roles_usi.md>) · [Manage service principal roles using the Databricks CLI →](<04_Manage_service_principal_roles_usi.md>) · section 3/4 of [Roles for managing service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to control access to service principals in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace admins can manage service principals roles for service principals that they have the **Service Principal Manager** role on using the admin settings page.

### View roles on a service principal

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Service principals**, click **Manage**.
5. Find and click the name.
6. Click the **Permissions** tab.

You can see the list of principals and the roles that they are granted on the service principal. You can also use the search bar to search for a specific principal or role.

### Grant roles on a service principal

You must have the **Service Principal Manager** role on a service principal in order to grant roles.

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Service principals**, click **Manage**.
5. Find and click the name.
6. Click the **Permissions** tab.
7. Click **Grant access**.
8. Search for and select the user, service principal, or group and choose the role or roles (**Service principal: Manager** or **Service principal: User**) to assign.

   Note

   Roles can be granted to any account-level user, service principal, or group, even if they are not a member of the workspace. Roles cannot be granted to workspace-local groups.

   Users with the **Service Principal Manager** role do not inherit the **Service Principal User** role. If you want the user to use the service principal to execute jobs, you will need to explicitly assign the **Service Principal User** role.
9. Click **Save**.

### Revoke roles on a service principal

You must have the **Service Principal Manager** role on a service principal in order to revoke roles.

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Service principals**, click **Manage**.
5. Find and click the name.
6. Click the **Permissions** tab.
7. Search for the user, service principal, or group to edit their roles.
8. On the row with the principal, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) and then select **Edit**. Alternatively, select **Delete** to revoke all of the roles for the principal.
9. Click **Edit**.
10. Click the **X** next to the roles that you want to revoke.
11. Click **Save**.
