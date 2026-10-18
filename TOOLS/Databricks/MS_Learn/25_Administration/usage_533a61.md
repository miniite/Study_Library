---
id: "TOOLS/Databricks/MS_Learn/25_Administration/usage_533a61"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/usage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Usage dashboards

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/usage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to access usage dashboards to monitor your Azure Databricks account spend.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/usage](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to import pre-built usage dashboards to your workspaces to monitor account- and workspace-level usage.

To access the Usage page, as an account admin go to the [account console](https://accounts.azuredatabricks.net) and click the **Usage** icon.

## Import a usage dashboard

Account admins can import customizable usage dashboards to any Unity Catalog-enabled workspace in their account, as long as the account admin is also a user of the target workspace. By default, the dashboards contain usage breakdowns by product, SKU name, and custom tags. Dashboards also contain an analysis of the most expensive usage source.

![Usage dashboard](<../_media/usage_dashboard_664990_7dcbb6.png>)

To import the dashboard:

1. From the [account console](https://accounts.azuredatabricks.net), click the **Usage** tab.
2. Click the **Setup dashboard** button.
3. Select the dashboard version.
   - **Usage Dashboard version 2.0 (Preview)**: includes cost forecasting and object-level cost drill-down.
4. Select whether you want the dashboard to reflect the entire account's usage or just the usage from the single workspace.
5. Select the workspace where you want to send the dashboard.
6. Click **Import**.

After you click **Import**, you are redirected to the new dashboard. The dashboard is fully customizable and can be published like any other dashboard. You can also reimport a new version of the dashboard at any time.

Note

To use the imported dashboard, a user must have the `SELECT` permissions on the `system.billing.usage` and `system.billing.list_prices` tables. The dashboard's data is subject to the `usage` table's retention policies. See [Which system tables are available?](<system_tables/_index.md>).
