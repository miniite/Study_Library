---
id: "TOOLS/Databricks/MS_Learn/11_Genie/talk_to_genie/06_Generate_visualizations_and_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Genie Agent to explore business data - Generate visualizations and tables

[← Review a response](<05_Review_a_response.md>) · [Review chats →](<07_Review_chats.md>) · section 6/9 of [Use a Genie Agent to explore business data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Ask natural-language questions of your company data in a Genie Agent, read SQL-backed responses with visualizations, and give feedback that authors can use to improve the agent over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/talk-to-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For many questions, Genie automatically generates a visualization and a result table. You can ask for a specific visualization to be included in a response. To hide an automatically generated visualization, click the ![Collapse button](<../../_media/collapse_icon_b24027_948043.png>) collapse button. To show it again, click **Show visualization**.

### Edit visualizations

You can edit visualizations in the chat window.

1. In the upper-right corner of the visualization, click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) edit button. An editing pane opens on the right side of the page.
2. Select a different chart type from the **Visualization** drop-down menu.
3. Configure the visualization using the options in the editing pane. For details on configuration options by chart type, see [AI/BI dashboard visualization types](<../../16_Business_intelligence/types/_index.md>).

### Save a visualization to a dashboard

You can save a visualization from a Genie Agent response to a new or existing dashboard.

1. In the upper-right corner of the visualization, click the ![Dashboard icon.](<../../_media/dashboardicon_57dc7a_544caa.svg>) button.
2. Select one of the following:
   - **Create new dashboard**: Enter a name for the new dashboard, then click **Create**.
   - **Add to existing dashboard**: Select an existing dashboard from the list, then click **Import**.

### Format results

To format a column in a result table, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the column heading, then click **Format** to view the available options. Formatting options depend on the column's data type.

![A numeric column with formatting options such as currency and percentage.](<../../_media/format_table_868249_272c94.png>)

### Download results and visualizations

To download results data as a CSV, click the ![Download icon.](<../../_media/downloadicon_85d41f_e69b68.svg>) download button in the response. You can download up to approximately 1GB of data. The final file size might be slightly more or less than 1GB, as the limit is applied to an earlier step than the final file download.

Note

In workspaces where [firewall support is enabled on the workspace storage account](<../../26_Security_compliance/firewall_support/_index.md>), CSV downloads are limited to 5,000 rows. Larger downloads fail with a 403 `AuthorizationFailure` error.

To download a visualization as a PNG, click the ![Download icon.](<../../_media/downloadicon_85d41f_e69b68.svg>) download button on the visualization.

### Copy results to clipboard

To copy results to your clipboard, click the ![Clipboard icon.](<../../_media/clipboardicon_bddb99_857b58.svg>) clipboard button in the response.
