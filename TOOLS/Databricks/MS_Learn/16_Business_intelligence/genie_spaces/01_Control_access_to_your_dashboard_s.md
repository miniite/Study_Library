---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/genie_spaces/01_Control_access_to_your_dashboard_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents with dashboards - Control access to your dashboard's Genie Agent

[← overview](<_index.md>) · [Ask Genie about a specific chart →](<02_Ask_Genie_about_a_specific_chart.md>) · section 1/6 of [Genie Agents with dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Genie Agents on AI/BI dashboards let viewers explore data in natural language and generate AI insights from charts. Learn how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces](https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To enable or configure a Genie Agent for your published dashboard:

1. Open your dashboard.
2. In the right panel, click **Settings**. Or, click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) the kebab menu > **Settings** to open settings.
3. Click **General**.
4. The **Enable Genie** toggle is on by default. Turn the toggle off if you want to disable the Genie Agent for dashboard viewers.
5. (Optional) To link an existing Genie Agent, select the **Link existing Genie Agent** radio button and paste in the associated URL. If you don't select this option, Databricks automatically generates a new Genie Agent based on your dashboard when you publish.



Important

When viewers use Genie, their questions are answered from the full dataset query results. If a dataset query includes sensitive columns or rows, that data becomes available to Genie even if it is not shown in visualizations. Define your datasets to include only the fields and rows you want users to access. See  [Permissions for Genie Agents](#permissions).

Note

Companion Genie Agents don't appear in your file browser or the Genie listing page. When you republish your dashboard with changes, the associated Genie Agent updates automatically to reflect the new datasets and visualizations.

## Open the Genie Agent

To open the published Genie Agent in a new window:

1. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the upper-right corner of the chat window
2. Click **Open Genie Agent**.

Note

You can't edit the instructions for automatically generated Genie Agents from the Genie Agent UI. The Genie Agent updates when you republish the dashboard with changes.
