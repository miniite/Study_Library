---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_service_principals/03_Remove_a_service_principal_from_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage service principals - Remove a service principal from a workspace

[← Assign a service principal to a workspace](<02_Assign_a_service_principal_to_a_wo.md>) · [Deactivate a service principal →](<04_Deactivate_a_service_principal.md>) · section 3/7 of [Manage service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to manage service principals for your Azure Databricks account and workspaces. A service principal is an identity that you create in Azure Databricks for use with automated tools, jobs, and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins and workspace admins can remove a service principal from a Azure Databricks workspace using the account console or the workspace admin settings page.

When a service principal is removed from a workspace, the service principal can no longer access the workspace, however permissions are maintained on the service principal. If the service principal is later added back to the workspace, it regains its previous permissions.

### Account console

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net)
2. In the sidebar, click **Workspaces**.
3. Click your workspace name.
4. On the **Permissions** tab, find the service principal.
5. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the far right of the service principal row and select **Remove**.
6. On the confirmation dialog, click **Remove**.

### Workspace admin settings

When a service principal is removed from a workspace, the service principal can no longer access the workspace, however permissions are maintained on the service principal. If the service principal is later added back to a workspace, it regains its previous permissions.

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Service principals**, click **Manage**.
5. Select the service principal.
6. In the upper-right corner, click **Delete**.
7. Click **Delete** to confirm.

## Assign the workspace admin role to a service principal

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Groups**, click **Manage**.
5. Select the `admins` system group.
6. Click **Add members**.
7. Select the service principal and click **Confirm**.

To remove the workspace admin role from a service principal, remove the service principal from the admin group.
