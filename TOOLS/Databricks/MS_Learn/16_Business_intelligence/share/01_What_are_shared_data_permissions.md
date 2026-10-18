---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/share/01_What_are_shared_data_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share a dashboard - What are shared data permissions?

[← overview](<_index.md>) · [Who can access your dashboard? →](<02_Who_can_access_your_dashboard.md>) · section 1/6 of [Share a dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to publish and share insights with your team using dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Shared data permissions allow you to share your dashboard with anyone in your Azure Databricks account, regardless of whether they have explicit access to underlying data and compute required to populate and update the dashboard.

When you publish a dashboard, you must choose one of the following settings:

- **Share data permission (default)**: Viewers run queries using the publisher's data permissions. This allows users to view the dashboard even if they do not have direct access to the underlying data. This might expose data to users who have not been granted direct access to it.
- **Individual data permission**:
  - Viewers run queries using their own credentials. Their data permissions determine what results they can see, and they must have access to the underlying data. Workspace membership is not required. Account users with appropriate data permissions can view the dashboard.
  - Compute access is always granted by the publisher’s credentials.

To effectively share insights from a dashboard, viewers must be able to access both the underlying data and the compute resources used to run the supporting queries. If you choose not to share with your data permissions, you must verify that viewers have the necessary permissions to access the data displayed on the dashboard. Use **Share data permissions** when sharing dashboards with users who do not have access to the underlying data or compute.

For draft dashboards, the viewer's data permissions are always applied, even if the dashboard is published with shared data permissions.

The following table summarizes the access and limitations granted by each publishing option.

| Publishing option | Who runs queries | Data access determined by | Who can view | Best for |
| --- | --- | --- | --- | --- |
| Share data permissions (default) | Publisher | Publisher’s permissions | Users and groups explicitly granted access. Users must be registered with the account, but do not require workspace access. | Consistent experience for users without workspace access |
| Individual data permissions | Each viewer | Viewer’s own permissions | Users explicitly granted dashboard access who have data permissions to the underlying data. Workspace membership is not required. | Users with direct data permissions, including account users who do not require workspace membership |
