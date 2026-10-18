---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboards"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboards

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to share insights with your team using AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use dashboards to build data visualizations and share reports with your team. AI/BI dashboards feature AI-assisted authoring, an enhanced visualization library, and a streamlined configuration experience so that you can quickly transform data into sharable insights. When published, your dashboards can be shared with anyone registered to your Azure Databricks account, even if they don't have access to the workspace.

## Author dashboards

| Feature | Description |
| --- | --- |
| [Author dashboards](<manage/_index.md>) | Learn how to create, view, organize, and delete dashboards. Collaborate on drafts and use keyboard shortcuts for efficient editing. |
| [Datasets](<datasets/_index.md>) | Define datasets from tables, views, or custom queries to power your dashboard visualizations. |
| [Visualizations](<visualizations/_index.md>) | Create charts and visualizations using AI-assisted authoring or manual configuration. Explore visualization types and formatting options. |
| [Filters](<filters/_index.md>) | Apply global, page-level, and widget-level filters to focus on specific data. Use cross-filtering and drill-through for interactive exploration. |
| [Custom calculations](<custom_calculations/_index.md>) | Create calculated fields and level-of-detail expressions to analyze your data without modifying the dataset. |
| [Dashboard settings](<settings.md>) | Customize your dashboard's theme, colors, fonts, and locale settings. |

## Share and collaborate

| Feature | Description |
| --- | --- |
| [Publish and share dashboards](<share/_index.md>) | Publish dashboards with shared or individual data permissions. Share at workspace and account levels. |
| [Schedule and subscribe](<schedule_subscribe/_index.md>) | Set up automated refresh schedules and email or Slack subscriptions for published dashboards. |
| [Embed dashboards](<embedding.md>) | Embed published dashboards in external websites and applications using iframes. |
| [Genie Agents](<genie_spaces/_index.md>) | Enable natural language data exploration by publishing Genie Agents with your dashboards. |

## Automate and integrate

| Feature | Description |
| --- | --- |
| [Import and export](<import_export.md>) | Transfer dashboards across workspaces by exporting and importing dashboard files. Edit dashboard files directly for advanced customization. |
| [Source control](<git_support.md>) | Use Git integration to version control your dashboards and collaborate with teams. |
| [Declarative Automation Bundles](<automate.md#bundles>) | Manage dashboards programmatically using Declarative Automation Bundles for infrastructure-as-code workflows. |
| [REST APIs](<workspace_dashboard_api/_index.md>) | Automate dashboard creation, management, and sharing using Azure Databricks REST APIs. |
| [Lakeflow Jobs](<../07_Data_Engineering/dashboard.md>) | Schedule dashboard updates using Lakeflow Jobs for automated workflow orchestration. |

## Monitor usage

| Feature | Description |
| --- | --- |
| [Monitor usage](<monitor_usage.md>) | Track dashboard creation, views, and interactions using audit logs and system tables. |

## Next steps

- **Get started with tutorials**: Follow step-by-step guides to create your first dashboard, use AI-assisted visualizations, and learn advanced techniques. See [Dashboard tutorials](<tutorials.md>).
- **Explore example dashboards**: Clone and customize pre-built dashboards to jump-start your analytics. See [Create a dashboard](<create_dashboard/_index.md>).
- **Optimize performance**: Learn about caching strategies and optimization techniques for large datasets. See [Dataset optimization and caching](<caching.md>).
- **Review limits**: Review numerical limits for dashboards, including page limits and other quotas. See [Dashboard limits](<limits.md>) and [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).
- **Connect to your data**: Understand how to define datasets and connect to tables, views, and custom queries. See [Create and manage dashboard datasets](<datasets/_index.md>).
