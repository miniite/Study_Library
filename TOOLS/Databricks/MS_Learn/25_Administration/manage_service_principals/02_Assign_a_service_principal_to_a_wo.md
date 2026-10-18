---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_service_principals/02_Assign_a_service_principal_to_a_wo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage service principals - Assign a service principal to a workspace

[← Sync service principals to your Azure Databricks account from your Microsoft Entra ID tenant + Add service principals to your account](<01_Sync_service_principals_to_your_Az.md>) · [Remove a service principal from a workspace →](<03_Remove_a_service_principal_from_a.md>) · section 2/7 of [Manage service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to manage service principals for your Azure Databricks account and workspaces. A service principal is an identity that you create in Azure Databricks for use with automated tools, jobs, and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins and workspace admins can assign service principals to a Azure Databricks workspace using the account console or the workspace admin settings page.

### Account console

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **Workspaces**.
3. Click your workspace name.
4. On the **Permissions** tab, click **Add permissions**.
5. Search for and select the service principal, assign workspace entitlements, and click **Save**.

### Workspace admin settings

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Service principals**, click **Manage**.
5. Click **Add service principal**.
6. Select an existing service principal.
7. Select entitlements for the service principal.
8. Click **Add**.
