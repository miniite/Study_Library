---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/looker_studio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/looker-studio"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Looker Studio

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/looker-studio)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Looker Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/looker-studio](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/looker-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to use Looker Studio with an Azure Databricks cluster or Databricks SQL warehouse (formerly Databricks SQL endpoint).

## Requirements

Before you connect to Looker Studio manually, you need the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

## Connect to Looker Studio manually

To connect to Looker Studio manually, do the following:

1. Go to <https://lookerstudio.google.com/data> and search for the Databricks connector.
2. Click **Authorize**, and sign in to your Google account.

   Note

   Databricks Connector for Data Studio use and transfer to any other app of information received from Google APIs will adhere to [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.
3. Enter your Databricks credentials. Enter `token` in the username field, and enter your personal access token in the password field.

   ![Authorize](<../_media/looker_studio_authorize_827c94_be2e45.png>)
4. For **Server Hostname**, enter the Databricks server hostname.

   ![Connection parameters](<../_media/looker_studio_connect_b62e4b_e806f9.png>)
5. For **SQL Warehouse**, select a SQL warehouse from the drop-down list. You can filter by keyword to search.
6. For **SQL Query**, write your SQL query. Your query must include the complete path with the catalog, the schema, and the table specified and enclosed in backticks.

   For example:

   ```
   select * from `catalog`.`schema`.`table` limit 100
   ```

   Note

   The maximum result size you can retrieve is 16MB.

## Reset your access

To revoke your authorization from a connector:

1. Find the Databricks data source card on the Looker Studio home page.
2. Click the kebab menu in the top right, and then click **Revoke Access**.

   ![Revoke access](<../_media/looker_studio_remove_access_b04f81_926000.png>)

## Allowlist Connector IP address

The Looker Studio Connector use [UrlFetchApp class](https://developers.google.com/apps-script/reference/url-fetch/url-fetch-app) by Google App Scripts to make API calls. UrlFetchApp use ip address from [IP ranges that Google makes available to users on the internet](https://www.gstatic.com/ipranges/goog.json), which is listed [here](https://support.google.com/a/answer/10026322).
