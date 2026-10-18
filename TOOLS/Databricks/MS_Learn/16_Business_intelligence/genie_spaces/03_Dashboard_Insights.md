---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/genie_spaces/03_Dashboard_Insights"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents with dashboards - Dashboard Insights

[← Ask Genie about a specific chart](<02_Ask_Genie_about_a_specific_chart.md>) · [Permissions for Genie Agents →](<04_Permissions_for_Genie_Agents.md>) · section 3/6 of [Genie Agents with dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Genie Agents on AI/BI dashboards let viewers explore data in natural language and generate AI insights from charts. Learn how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces](https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Dashboard AI Insights** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Dashboard Insights uses Genie to analyze the charts on a published dashboard page and surface notable findings, such as trends, outliers, comparisons, and top drivers. Viewers can review the findings as insight cards and ask Genie follow-up questions instead of scanning every chart. In the Genie panel, the feature appears as **Key Insights**.

### Requirements

To use Dashboard Insights, the following must be true:

- A workspace admin has turned on the **Dashboard AI Insights** preview.
- The dashboard is published with shared data permission (embedded credentials). Dashboard Insights isn't available on dashboards that use viewer credentials.
- Genie is enabled on the published dashboard.
- The dashboard page contains at least one line, bar, area, or combo chart.

### Generate insights

To generate insights for a dashboard page:

1. Open a published dashboard and click **Ask Genie**.
2. In the **Key Insights** section of the Genie panel, click **Generate insights**. Genie scans the supported charts on the current page and generates insight cards. Generation can take a few moments.
3. Review the insight cards. Each card summarizes one finding and shows a category tag, such as **Trend** or **Outlier**.
4. Click a card to see the full details. To go to the chart that an insight describes, click ![Chart line icon.](<../../_media/chartlineicon_bc14e3_0f15b7.svg>) the chart icon next to the insight title.
5. (Optional) To rate an insight, click ![Thumbs up icon.](<../../_media/thumbsupicon_88af03_748b4b.svg>) the thumbs up icon or ![Thumbs down icon.](<../../_media/thumbsdownicon_e32096_e94b48.svg>) the thumbs down icon next to **Is this useful?**.

To regenerate insights for the page, click ![Refresh icon.](<../../_media/refreshicon_5cd452_286656.svg>) the refresh icon in the **Key Insights** section.

### Ask follow-up questions

After you review the insights, type a follow-up question in the Genie chat to explore a finding further. For example:

- "Why did revenue drop last week?"
- "Which region is driving this increase?"
- "Show me the trend for the last 90 days."

Genie answers using the dashboard's data, the same as any other Ask Genie conversation. To focus a question on one chart, see [Ask Genie about a specific chart](#genie-chart-details).

### How insights are cached

Genie caches insights for each page and labels each set so you can tell whether it's current:

- Insights are stored per dashboard page. When you return to a page, Genie shows the insights it already generated.
- If you click the refresh icon and the insights are still current, Genie shows **Insights are already up to date**.
- Each set of insights shows when it was generated, such as **Generated 5 minutes ago**.
- Insights are generated using the dashboard's default filter values. If you change filters after the insights are generated, the generation label indicates that your filters differ from the ones the insights used.
