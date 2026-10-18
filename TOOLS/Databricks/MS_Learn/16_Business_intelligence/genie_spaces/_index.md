---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/genie_spaces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents with dashboards

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces)

<!-- explainer:start -->
> **From Microsoft Learn** - Genie Agents on AI/BI dashboards let viewers explore data in natural language and generate AI insights from charts. Learn how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces](https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Published dashboards include a Genie Agent by default to allow business users to explore data using natural language. A Genie Agent is a no-code interface that provides an **Ask Genie** button on published dashboards, allowing viewers to chat with the data instead of relying only on predefined visualizations. The **Ask Genie** button is available to viewers both in the workspace and when dashboards are embedded using [basic embedding](<../basic/_index.md>). See [Genie Agents](<../../11_Genie/genie_agents.md>).

When you publish your dashboard, the **Enable Genie** toggle is on by default, and Databricks automatically generates a Genie Agent based on your dashboard datasets and visualizations. Alternatively, you can link to an existing Genie Agent or turn off the toggle to disable Genie.

Companion Genie Agents use [Genie Agents concepts](<../../11_Genie/concepts/_index.md>), which enables Genie to reason across multiple steps and data sources to answer complex questions.

Viewers can also have Genie scan a dashboard page and summarize notable findings as insight cards. See [Dashboard Insights](#dashboard-insights).

For more information about Genie Agents, see [Genie Agents](<../../11_Genie/genie_agents.md>).

Note

Ask Genie is only available in basic embedding. Ask Genie is not supported in [Ask Genie is not available in external embedding](<../external_embed/_index.md>). For external embedding scenarios, use the [Genie Conversation API](<../../11_Genie/conversation_api/_index.md>) to integrate natural language querying capabilities.

## Sections (read in order)

1. [Control access to your dashboard's Genie Agent](<01_Control_access_to_your_dashboard_s.md>)
2. [Ask Genie about a specific chart](<02_Ask_Genie_about_a_specific_chart.md>)
3. [Dashboard Insights](<03_Dashboard_Insights.md>)
4. [Permissions for Genie Agents](<04_Permissions_for_Genie_Agents.md>)
5. [Edit your dashboard's Genie Agent description](<05_Edit_your_dashboard_s_Genie_Agent.md>)
6. [Limitations](<06_Limitations.md>)
