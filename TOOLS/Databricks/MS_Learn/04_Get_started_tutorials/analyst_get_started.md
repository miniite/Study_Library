---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/analyst_get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/analyst-get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Explore dashboards and query data in Genie One

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/analyst-get-started)

<!-- explainer:start -->
> **From Microsoft Learn** - Get started as a business analyst using Genie One. View dashboards, ask natural language data questions with Genie, and discover the assets shared with you.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/analyst-get-started](https://learn.microsoft.com/en-us/azure/databricks/getting-started/analyst-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial introduces Genie One, a simplified Azure Databricks interface for business users.

This tutorial walks you through:

- Opening the Genie One interface
- Discovering and searching for assets shared with you
- Viewing an AI/BI dashboard
- Asking natural language questions about dashboard data using Genie

## Requirements

- You must have the **Consumer access** entitlement in your workspace. See [What is consumer access?](<../11_Genie/consumers.md>).
- Your workspace administrator must have shared at least one dashboard with you.

## Step 1: Open Genie One

If your only entitlement is **Consumer access**, you land on the Genie One home page after signing in.

If you have additional entitlements such as **Workspace access** or **Databricks SQL access**, click ![App icon.](<../_media/appicon_0c97af_b070cd.svg>) in the upper-right corner of the workspace and select **Genie One**.

## Step 2: Discover your assets

Use the Genie One home page to find the assets available to you.

1. In the **For you** section, browse recently opened assets, favorites, and items trending in your workspace.
2. Click **Dashboards** or **Genie Agents** in the left navigation to see all assets of that type shared with you.
3. To search for a specific asset by name, type in the search bar at the top of the page.
4. To filter results, click ![Environment icon.](<../_media/slidersicon_6a6c6b_48efa1.svg>) on the left of the listing page:
   - **Type**: Show only dashboards or Genie Agents.
   - **Status**: Show only **Certified** assets or your **Favorites**.
   - **Owner**: Search by the asset owner's user ID.
   - **Last modified**: Filter by how recently the asset was updated.
5. To mark an asset as a favorite, click the star icon next to the asset's name.

## Step 3: View a dashboard

Dashboards display pre-built charts and metrics prepared by your team.

1. Click **Dashboards** to open the dashboards listing page.
2. Click a dashboard to open it.
3. Interact with the visualizations by using filters, hovering over data points, and scrolling through the charts.

## Step 4: Ask Genie data questions

While viewing a dashboard, you can ask natural language questions about the data using the built-in **Ask Genie** button.

1. From an open dashboard, click **Ask Genie**. A chat window opens on the right side of the dashboard.
2. In the chat box, type a question about the data, such as "What were the top 5 products by sales last quarter?"
3. Review the answer. Genie returns a table, chart, or summary based on the dashboard data.



## Next steps

Now that you know the basics of Genie One, you can:

- Learn about the full Genie One interface. See [Use Genie One](<../11_Genie/genie_one/_index.md>).
- Explore AI/BI dashboards. See [Dashboards](<../16_Business_intelligence/dashboards.md>).
- Learn about asking Genie questions from a dashboard. See [Genie Agents with dashboards](<../16_Business_intelligence/genie_spaces/_index.md>).
- Understand what consumer access includes. See [What is consumer access?](<../11_Genie/consumers.md>).
