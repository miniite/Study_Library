---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/salesforce_data_cloud/02_Create_a_Salesforce_connected_app"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Salesforce Data 360 - Create a Salesforce connected app

[← Requirements](<01_Requirements.md>) · [Create an Azure Databricks connection →](<03_Create_an_Azure_Databricks_connect.md>) · section 2/5 of [Run federated queries on Salesforce Data 360](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Salesforce Data 360 data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud](https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Salesforce connected apps allow an external application to integrate with Salesforce using APIs and standard protocols. This section describes how to create a connected app using SSO to allow Databricks to authenticate with Salesforce.

Note

For more detailed instructions, see [Create a Connected App](https://help.salesforce.com/s/articleView?id=sf.connected_app_create.htm&type=5) in the Salesforce Data 360 documentation.

To create a Salesforce connected app, do the following:

1. In the upper-right of Data 360, click **Setup**.
2. Under **Platform Tools**, click **Apps > App Manager**.
3. Click **New Connected App**.
4. Enter a **Name** and a **Contact** email address.
5. Enable **OAuth settings**:
   1. Enter the **Callback URL**, in the following format: `https://<databricks_instance_url>/login/oauth/salesforce.html`. For example: `https://cust-success.cloud.databricks.com/login/oauth/salesforce.html`.
   2. (Optional) If you plan to use SQL to create the Azure Databricks connection and the foreign catalog in the next step, your Salesforce Connected App also needs to support the redirect URI `https://login.salesforce.com/services/oauth2/success`. This isn't needed if you plan to use Catalog Explorer to create the Azure Databricks connection and the foreign catalog. Databricks recommends using Catalog Explorer because it requires fewer manual steps than other methods.
   3. Add the following **Scopes**:
      - Access all Data 360 API resources (**cdp\_api**)
      - Manage user data via APIs (**api**)
      - Perform ANSI SQL queries on Data 360 data (**cdp\_query\_api**)
      - Perform requests at any time (**refresh\_token, offline\_access**)
   4. Click **Save**.
   5. Click **Continue**.
6. On the **Connected App overview** page, click **Manage Consumer Details**. You will prompted to authenticate.
7. Upon successful authentication, **Consumer key** and **Consumer secret** are revealed. Save these values. You'll need them when you create an Azure Databricks connection.
