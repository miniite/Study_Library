---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/share/06_Manage_dashboard_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share a dashboard - Manage dashboard permissions

[← Use a service principal to publish and share dashboards](<05_Use_a_service_principal_to_publish.md>) · [overview ↑](<_index.md>) · section 6/6 of [Share a dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to publish and share insights with your team using dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can securely share dashboards with anyone in your account. For users who are assigned to your workspace, you can grant access and set varying permission levels as you would with other workspace objects. For users who are not assigned to your workspace, you can share dashboards at the account level, allowing registered users to view and run your dashboard.

For details on how admins can set up your account for sharing at the account level, see [AI/BI administration guide](<../admin/_index.md>).

For information about permission levels on dashboards, see [Dashboard ACLs](<../../26_Security_compliance/access_control/_index.md>).

### Transfer dashboard ownership

Only workspace admins can transfer ownership of a dashboard. To change the owner of a dashboard, a workspace admin can use the dashboard permissions dialog or the Lakeview REST API. See [Transfer ownership of a dashboard](<../admin/_index.md>).

Note

Dashboard ownership does not grant special privileges. The owner has the same access as any user with CAN MANAGE permission on the dashboard.
