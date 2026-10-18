---
id: "TOOLS/Databricks/MS_Learn/25_Administration/email"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/email"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage workspace email settings

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/email)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage your workspace's email settings and when users get email notifications for certain events.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/email](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/email); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As a workspace admin user, you can configure when users get emails for certain events. To manage the email settings:

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Notifications** tab.
3. Enable or disable your desired email settings.

You can also update the notification destinations from this page. For more information on notification destinations, see [Manage notification destinations](<notification_destinations/_index.md>).

## Available email settings

- **Enable dashboard email subscriptions**: Enable users to subscribe to dashboards in the workspace. See [Workspace admin subscription controls](<../16_Business_intelligence/admin/_index.md>).
- **MLflow model registry email notification**: Enable or disable emails about activity on registered models and model versions for the workspace. See [Control notification preferences](<../15_Machine_learning/workspace_model_registry/_index.md>).
- **Enable default email destinations for access requests in UC**: Enable default email destinations to ensure that access requests are delivered even when no destination is manually configured for an object. See [Configure access request destinations](<../27_Unity_Catalog/access_request_destinations.md>).
