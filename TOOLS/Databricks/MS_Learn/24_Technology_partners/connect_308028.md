---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/connect_308028"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up the Databricks Connector for Google Sheets

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/connect)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect the Databricks Connector for Google Sheets to your Azure Databricks workspace and select a SQL warehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/connect](https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use the *Databricks Connector for Google Sheets*, you must first connect to your Azure Databricks workspace and select a SQL warehouse. This page describes how to set up the initial connection and how to switch to a different workspace.

## Prerequisites

- Create an Azure Databricks workspace. See [Create a workspace](<../25_Administration/workspace.md>).
- Create an Azure Databricks SQL warehouse. See [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- Have access to [Google Sheets](https://sheets.new/).
- Install the [Databricks Connector for Google Sheets](https://workspace.google.com/marketplace/app/databricks_connector_for_google_sheets/465517936903?flow_type=2).
- If your Azure Databricks workspace has IP access lists enabled, the account admin must add the Google Cloud IP list to the allow list.
  - To learn more about IP access lists, see [Configure IP access lists for the account console](<../26_Security_compliance/ip_access_list_account.md>).
  - For the Google Cloud IP list, see [this IP list](https://www.gstatic.com/ipranges/goog.json).

## Connect to Azure Databricks workspace

After installing the Databricks Connector for Google Sheets, import data from Azure Databricks into Google Sheets by connecting to an Azure Databricks workspace:

1. In the Google Sheets menu bar, click **Extensions > Databricks Connector > Launch sidebar** to open the connector.

   ![Launch Databricks Connector in Google Sheets](<../_media/sheets_menubar_591f0b_2a5fea.png>)
2. In the **Login** dialog, enter your Azure Databricks workspace URL, including the `?o=<workspace-id>` parameter. For information about finding your workspace URL and workspace ID, see [Get identifiers for workspace objects](<../05_Workspace_UI/workspace_details.md>).

   - Per-workspace URL: `https://adb-<workspace-id>.<random-number>.azuredatabricks.net/?o=<workspace-id>`
   - [Custom URL](<../25_Administration/custom_url.md>): `https://<custom-url>.azuredatabricks.net/?o=<workspace-id>`
3. Click **Sign in**.
4. A dialog prompts you to sign in or shows your login status.
5. After logging in, select which SQL warehouse to use. In the Databricks Connector sidebar, under the **New import** tab, choose a Databricks SQL warehouse by clicking the circle in the upper right of the connector sidebar and selecting your preferred Databricks SQL warehouse. The connector starts the chosen SQL warehouse.

   ![Switch DBSQL warehouse in Google Sheets connector](<../_media/db_connector_sidebar_a40049_cac8e5.png>)

## Change Azure Databricks workspace

To change the Azure Databricks workspace you are connected to:

1. Select **Extensions > Databricks Connector > Change workspace**.
2. Enter the new workspace URL, including the `?o=<workspace-id>` parameter, and authenticate to the workspace.

## Next steps

- [Query Azure Databricks data in Google Sheets](<query_data_821588/_index.md>)
- [Use Genie One in Google Sheets](<genie_f629f1.md>)
