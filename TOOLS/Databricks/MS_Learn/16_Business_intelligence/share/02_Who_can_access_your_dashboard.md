---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/share/02_Who_can_access_your_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share a dashboard - Who can access your dashboard?

[← What are shared data permissions?](<01_What_are_shared_data_permissions.md>) · [Publish a dashboard →](<03_Publish_a_dashboard.md>) · section 2/6 of [Share a dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to publish and share insights with your team using dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can share dashboards with users and groups in your Azure Databricks account or workspace. Workspace users with the Databricks SQL entitlement, can be assigned varying levels of permissions that control how they interact with your dashboards. Users with the **Consumer access** entitlement and account users are limited to view-only access to your dashboard. They can view and run the dashboard, but they cannot edit it or the underlying datasets that support it. This access level aligns with view-only roles in other data visualization systems, with the added benefit of not requiring a special license.

### Workspace user access

Workspace members are granted entitlements that control how they interact with the Azure Databricks workspace.

Users with the Databricks SQL entitlement can be granted permission to access draft and published dashboards.

- Can access both draft and published versions of a dashboard. They must have at least CAN EDIT permission in order to modify and republish a draft. To view all permission levels and associated abilities, see [Dashboard ACLs](<../../26_Security_compliance/access_control/_index.md>).

Users with the **Consumer access** entitlement are restricted to read-and-run-only access. They can run the dashboard, apply filters, interact with visualizations, and share the dashboard URL with other workspace users. They cannot create or edit a dashboard or change its sharing settings. To learn more about the **Consumer access** entitlement, see [Manage entitlements](<../../26_Security_compliance/entitlements.md>).

Dashboards inherit the workspace permissions set on the enclosing folder. By default, dashboards are stored in the `/Workspace/Users/<username>` directory. Anyone who has access to the enclosing folder can also access your dashboard. Only workspace admins can change ownership of a dashboard. See [AI/BI administration guide](<../admin/_index.md>).

### Account user access

Registered members of your Azure Databricks account without workspace access can be granted access to a view-only copy of a dashboard. They use the publisher's credentials to access compute resources and should be assigned appropriate permissions to access the underlying data. Members without access to the workspace cannot access the draft version of the dashboard and do not see the Azure Databricks workspace navigational elements in the left sidebar or near the top of the screen. The following image shows an account user's view as they navigate to different shared dashboards.

![Example account user's view showing access to multiple dashboards, browsing the dashboard list, and opening a new dashboard.](<../../_media/account_user_view_f8dbbd_5fdfbd.gif>)

For members of your account to access shared dashboards, an administrator must first register them with your Azure Databricks account. Dashboard account-level sharing supports email and one-time passcode authentication, and unified login with single sign-on (SSO). This step restricts access to the shared dashboard to only designated members of the account, rather than allowing anyone with the link to view it. See [AI/BI administration guide](<../admin/_index.md>).

Account users who are not members of a workspace cannot access dashboard data from workspace-bound securables, such as workspace-bound catalogs, even if they have permissions to the underlying tables or catalogs. Workspace-bound objects require workspace access by design. Dashboard widgets that query workspace-bound securables do not display data for account users.

To learn more about how account-user access compares to **Consumer access**, see  [Consumer access vs account users](<../../26_Security_compliance/entitlements.md#consumer-vs-account>).
