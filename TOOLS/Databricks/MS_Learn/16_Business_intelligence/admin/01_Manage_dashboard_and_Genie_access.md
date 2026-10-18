---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/admin/01_Manage_dashboard_and_Genie_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI administration guide - Manage dashboard and Genie access

[← overview](<_index.md>) · [Configure Slack or Microsoft Teams notifications →](<02_Configure_Slack_or_Microsoft_Teams.md>) · section 1/2 of [AI/BI administration guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about available settings and controls for sharing and accessing AI/BI products.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Users are granted entitlements at the workspace level that control how they interact with the Azure Databricks workspace. See [Manage entitlements](<../../26_Security_compliance/entitlements.md>) for details about each access type.

Dashboards and Genie Agents can be securely shared with the following user types:

- **Workspace users**: Permissions are scoped to the workspace where they are a member. To access multiple workspaces, they must be added to each workspace individually. Their access is controlled by entitlements that determine how they interact with data assets.
  - With the **Databricks SQL access** entitlement: Users can create new dashboards and Genie Agents. Access can be granted to view, edit, and manage draft and published dashboards. Access can be granted to compute and Unity Catalog governed data.
  - With the **Consumer access** entitlement: Users can be granted access to published dashboards. Access can be granted to compute and Unity Catalog governed data. To learn more, see [What is consumer access?](<../../11_Genie/consumers.md>).
- **Account users**: Can be granted access to published dashboards with shared data permissions. Account users must be registered to your Azure Databricks account, but they do not need access to any additional resources or to be added to a workspace. Account users can be assigned as recipients for dashboards or Genie Agents across any workspace in the account. See [Share a dashboard](<../share/_index.md>) to learn more about published dashboards and shared data permissions.

To select each principal's entitlements—including consumer access—when you add them to a workspace, see [Migrate workspace entitlement control](<../../26_Security_compliance/system_group_entitlements_migration/_index.md>). For more information about entitlements, see [Manage entitlements](<../../26_Security_compliance/entitlements.md>).

### Capabilities by access type

The following table summarizes the capabilities associated with each access type:

| Capability | Account member access | Consumer access | Databricks SQL access |
| --- | --- | --- | --- |
| View/run dashboards | ✓ | ✓ | ✓ |
| View/run Genie Agents | ✓ | ✓ | ✓ |
| Enforce row- and column-level security on view |  | ✓ | ✓ |
| Query SQL warehouses using BI tools |  | ✓ | ✓ |
| Access Unity Catalog-governed data through third-party BI tools |  | ✓ |  |
| Read/write AI/BI dashboards |  |  | ✓ |
| Read/write Genie Agents |  |  | ✓ |

Note

Account users can view dashboards published with shared or individual data permissions. However, account users cannot access data from workspace-bound securables, such as workspace-bound catalogs.

### Network considerations

If IP access lists are configured, dashboards are only accessible if users access them from within the approved IP range, such as when using a VPN. This applies to all users, regardless of whether they are assigned to a workspace. For more information on configuring access, see [Manage IP access lists](<../../26_Security_compliance/ip_access_list.md>).

### User and group management

All users registered with Azure Databricks belong to your Azure Databricks account. Registering a user in an Azure Databricks account establishes a verifiable identity that Azure Databricks can use for authentication when that user views a shared dashboard or Genie Agent. Organizing individual users into groups can make sharing easier for authors and editors. For example, an author can share with a single, named group instead of sharing with each user in the account.

Note

Users must have the appropriate data and compute privileges to interact with a Genie Agent, which can only be granted to workspace users.

Users can also share dashboards with any user, service principal, or group in Microsoft Entra ID using automatic identity management. When shared, those users, service principals, and members of groups are automatically added to the Azure Databricks account upon login. They are not added to the dashboard's originating workspace. Automatic identity management is enabled by default for accounts created after August 1, 2025. For more information, see [Automatic identity management](<../../25_Administration/automatic_identity_management/_index.md>).

Users and groups can have access to zero, one, or multiple workspaces. Authors can add users and groups to a **People with access** list to assign specific permissions, as with other workspace objects, when sharing a dashboard or Genie Agent.

For dashboards, they can configure **Sharing settings** with one of the following options:

- Only people with access can view
- Anyone in my account can view

If a dashboard is published with shared data permissions and shared with a specific user, group, or all users in the account, those users can access it regardless of whether they have access to the originating workspace.

The following image shows the relationship between users and groups at the workspace and account levels.

![Account level SCIM diagram with dashboard sharing](<../../_media/lakeview_acct_sharing_azure_99cdb9_e866fd.png>)

No additional configuration is required beyond account registration. Users do not need to be assigned to a workspace or given access to compute resources.

## Manage dashboard embedding

Users can securely embed dashboards in external websites and applications. Each embedding option requires a workspace admin to configure settings and permissions. To learn how to manage embedding settings, see [Manage dashboard and Genie Agent embedding](<../embed.md>).

## Workspace admin subscription controls

Workspace admins can prevent users from distributing dashboards using subscriptions. Changing this setting prevents all users from adding email subscribers to scheduled dashboards. Dashboard editors cannot add subscribers, and dashboard viewers do not have the option to subscribe to a scheduled dashboard.

To prevent sharing email updates:

1. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
2. In the **Settings** sidebar, click **Notifications**.
3. Turn the **Enable dashboard email subscriptions** option off.

If this setting is off, existing subscriptions are paused, and no one can modify existing subscription lists. If this setting is turned back on, subscriptions resume using the existing list.
