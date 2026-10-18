---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/share/05_Use_a_service_principal_to_publish"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share a dashboard - Use a service principal to publish and share dashboards

[← Share a published dashboard](<04_Share_a_published_dashboard.md>) · [Manage dashboard permissions →](<06_Manage_dashboard_permissions.md>) · section 5/6 of [Share a dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to publish and share insights with your team using dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the REST API to publish and share dashboards with shared data permissions associated with a service principal. When users run API calls with the service principal's token, they access data under the service principal's permissions. This setup lets users who lack direct data or compute permissions view the dashboard and run queries, as long as they're registered with your Azure Databricks account.

To publish a dashboard with service principal credentials, you first authenticate as the service principal to obtain an OAuth access token, then use that token to call the dashboard publish API endpoint with `embed_credentials` set to `true`. The dashboard is published with the service principal's credentials embedded, allowing viewers to access the dashboard without requiring direct permissions to the underlying data or compute resources.

For step-by-step instructions and API examples, see [Publish a dashboard with service principal credentials](<../dashboard_crud_api/_index.md>). For additional details about using the REST API to manage dashboards, see [Lakeview](https://docs.databricks.com/api/workspace/lakeview) in the REST API reference.

## Download a published dashboard

After a published dashboard loads, use the following steps to download it as a PDF:

- Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) near the upper-right corner of the dashboard.
- Click **Download as PDF**.
