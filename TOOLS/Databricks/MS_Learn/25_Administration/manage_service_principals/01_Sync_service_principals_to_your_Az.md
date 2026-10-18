---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_service_principals/01_Sync_service_principals_to_your_Az"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage service principals - Sync service principals to your Azure Databricks account from your Microsoft Entra ID tenant + Add service principals to your account

[← overview](<_index.md>) · [Assign a service principal to a workspace →](<02_Assign_a_service_principal_to_a_wo.md>) · section 1/7 of [Manage service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to manage service principals for your Azure Databricks account and workspaces. A service principal is an identity that you create in Azure Databricks for use with automated tools, jobs, and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Sync service principals to your Azure Databricks account from your Microsoft Entra ID tenant

You can sync Microsoft Entra ID service principals automatically from your Microsoft Entra ID tenant to your Azure Databricks account using automatic identity management. Databricks uses Microsoft Entra ID as the source, so any changes to users or group memberships are respected in Azure Databricks.

Automatic identity management is enabled by default for accounts created after August 1, 2025. See [Automatic identity management](<../automatic_identity_management/_index.md>).

SCIM provisioning does not support syncing service principals.

Account admins and workspace admins can add service principals to the Azure Databricks account using the account console or the workspace admin settings page.

Service principals can either be created in Azure Databricks or linked from an existing Microsoft Entra ID service principal. See [Databricks and Microsoft Entra ID service principals](<../service_principals.md#user-ms-managed>). When automatic identity management is enabled, you can search for and add service principals directly from Microsoft Entra ID.

Account admins and workspace admins can add service principals to the Azure Databricks account using the account console or the workspace admin settings page.

### Account console

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **User management**.
3. On the **Service principals** tab, click **Add service principal**.
4. Under **Management**, choose **Databricks managed** or **Microsoft Entra ID managed**.
5. If you chose **Microsoft Entra ID managed**, under **Microsoft Entra application ID**, paste the application (client) ID for the service principal.
6. Enter a name for the service principal.
7. Click **Add**.

### Workspace admin settings

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Service principals**, click **Manage**.
5. Click **Add service principal**.
6. Click **Add new**.
7. Select **Databricks managed** or **Microsoft Entra ID managed**. If you select **Microsoft Entra ID managed**, paste the application (client) ID for the service principal.
8. Enter a name for the service principal.
9. Click **Add**.

## Assign account-level admin roles to a service principal

Note

The **Service principal** details page only displays roles that are directly assigned to the service principal. Roles inherited through group membership are active but their toggles are not shown as enabled in the UI.

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **User management**.
3. On the **Service principals** tab, find and click the username.
4. On the **Roles** tab, select one or more roles.
