---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_groups/02_Add_groups_to_your_account"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage groups - Add groups to your account

[← Sync groups to your Azure Databricks account from your Microsoft Entra ID tenant](<01_Sync_groups_to_your_Azure_Databric.md>) · [Add members to a group →](<03_Add_members_to_a_group.md>) · section 2/10 of [Manage groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn how admins create and manage Azure Databricks groups. Groups make it easier to assign access to workspaces, data, and other securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins and workspace admins can add groups to the Azure Databricks account using the account console or the workspace admin settings page.

### Account console

1. As an account admin, log in to the account console.
2. In the sidebar, click **User management**.
3. On the **Groups** tab, click **Add group**.
4. Enter a name for the group.
5. Click **Confirm**.
6. When prompted, add users, service principals, and groups to the group.

### Workspace admin settings

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click the **Identity and access** tab.
4. Next to **Groups**, click **Manage**.
5. Click **Add Group**.
6. Click **Add new**.
7. Enter a name for the group and select entitlements.
8. Click **Add**.
