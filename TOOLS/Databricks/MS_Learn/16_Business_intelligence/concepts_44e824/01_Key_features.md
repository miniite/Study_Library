---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/concepts_44e824/01_Key_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard concepts - Key features

[← overview](<_index.md>) · [Common use cases →](<02_Common_use_cases.md>) · section 1/7 of [Dashboard concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn about AI/BI dashboards, a data visualization platform for building interactive reports and sharing insights across your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts](https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI/BI dashboards provide a comprehensive set of features to support data visualization and collaboration:

| Feature | Description |
| --- | --- |
| [AI-assisted authoring](<../../11_Genie/dashboard_agent.md>) | Use Genie Code to generate visualizations from natural language prompts, reducing the time needed to create complex charts and calculations. |
| [Genie for dashboard insights](<../genie_spaces/_index.md>) | Ask questions about your dashboard data using natural language. Published dashboards include a companion Genie Agent that lets viewers explore data conversationally without relying on predefined visualizations. |
| [Governed data models](<../datasets/_index.md>) | Define datasets from tables, views, metric views, or custom SQL queries. Datasets inherit Unity Catalog permissions and are bundled with dashboards when sharing, importing, or exporting. |
| [Custom calculations](<../custom_calculations/_index.md>) | Create calculated measures and dimensions without modifying the source dataset. Build complex metrics using level-of-detail expressions and window functions. |
| [Interactive filtering](<../filters/_index.md>) | Apply global, page-level, and widget-level filters. Enable cross-filtering and drill-through for interactive data exploration. |
| [Account-level sharing](<../share/_index.md>) | Publish dashboards to share across workspaces and with users who don't have workspace access. Control permissions at workspace and account levels. |
| [Monitoring](<../monitor_usage.md>) | Track dashboard activity using audit logs and system tables. Monitor who views, edits, and interacts with your dashboards for usage analysis and compliance. |
| [Automation and source control](<../automate.md>) | Manage dashboards as code using bundles, automate workflows with REST APIs, and version-control your work with Git. Import and export dashboards across workspaces and environments. |
