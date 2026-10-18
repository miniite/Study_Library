---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/get_started_consumer/04_Request_access_to_data_products_in"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access data products in Databricks Marketplace (Unity Catalog-enabled workspaces) - Request access to data products in the Marketplace

[← Browse Databricks Marketplace listings](<03_Browse_Databricks_Marketplace_list.md>) · [Access the shared data using Unity Catalog →](<05_Access_the_shared_data_using_Unity.md>) · section 4/8 of [Access data products in Databricks Marketplace (Unity Catalog-enabled workspaces)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to access data products in Databricks Marketplace. This article is intended for data consumers on Databricks workspaces that are enabled for Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer](https://learn.microsoft.com/en-us/azure/databricks/marketplace/get-started-consumer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To request access to data products, you must be logged into an Azure Databricks workspace. Some data products are available immediately, and others require provider approval and transaction completion using provider interfaces.

### Requirements

See [Requirements](#requirements). To access data products in the Marketplace, you must have at least the `USE MARKETPLACE ASSETS` privilege on the Unity Catalog metastore that is attached to the workspace that you are using.

### Get access to data products that are instantly available

Some data products are available instantly, requiring only that you request them and agree to terms. These are listed under the **Free and instantly available** heading on the Marketplace landing page, are identified on the listing tile as **Free**, and are identified as **Instantly available** on the listing detail page.

1. When you've found a listing you're interested in on the Marketplace landing page, click the listing to open the listing detail page.
2. Click the **Get instant access** button and accept the Databricks terms and conditions.
3. (Optional) Under **More options**, modify the suggested catalog name.

   The catalog name is displayed in Catalog Explorer in your Azure Databricks workspace, and it is used in the three-part namespace (catalog.schema.table|volume|view) in queries. You can change the default name.
4. Click the **Get instant access** button.
5. Click the **Open** button to view the data product, which appears as a read-only catalog in Catalog Explorer.

   For information about managing access to catalogs in Azure Databricks, see [Access the shared data using Unity Catalog](#access).

If sample notebooks are available, they appear under the **Sample notebook** heading in the listing.

To view a notebook, click the **Preview notebook** button. To import a notebook into your Azure Databricks workspace so that you can run it, click **Preview notebook** and then click **Import Notebook**. See [Databricks notebooks](<../../20_Notebooks/notebooks.md>).

### Request data products that require provider approval

Some data products require provider approval, typically because a commercial transaction is involved, or the provider might prefer to customize data products for you. These listings are identified on the listing detail page as **By request** and include a **Request access** button.

1. When you've found a listing you're interested in on the Marketplace landing page, click the listing to open the listing detail page.
2. Click the **Request access** button.
3. Enter your name, company, and a brief description of your intended use for the data product.
4. Accept the Databricks terms and conditions and click **Request access**.
5. You will be notified by email when the provider has completed their review of your request.

   You can also monitor the progress of your request on the My Requests page in Marketplace. See [Manage shared Databricks Marketplace data products](<../manage_requests_consumer.md>). However, any transactions that follow will use provider communications and payment platforms. No commercial transactions are handled directly on Databricks Marketplace.
6. When your transaction is complete, the data provider will make the data product available to you as a read-only catalog in your workspace.

   For information about managing access to catalogs in Azure Databricks, see [Access the shared data using Unity Catalog](#access).

### Get access to external MCP servers

Model Context Protocol (MCP) servers provide tools and APIs that agents can use to interact with external systems. In Azure Databricks Marketplace, you can install external MCP servers to use with agent development in Azure Databricks, including [Supervisor Agent](<../../13_Develop_agents/multi_agent_supervisor/_index.md>) and [AI Playground](<../../04_Get_started_tutorials/gen_ai_llm_agent.md>).

When you install an external MCP server from Marketplace, it creates an MCP service in the Unity Catalog schema that you select and an underlying HTTP connection. Your agents can use the MCP service to access the server's tools. You can install the same MCP server multiple times.

For more information on using installed MCP servers in your agents or connecting to custom MCP servers not in Marketplace, see [MCPs](<../../12_Unity_Gateway/mcp_tools.md>).

To install an MCP server:

1. Find the MCP server listing in the Marketplace or in the **Agents > MCP Servers** tab.
2. Click **Install** on the listing card or detail page.
3. On the installation dialog, configure the MCP service:

   - **Catalog:** Select the catalog where you want to create the MCP service.
   - **Schema:** Select the schema where you want to create the MCP service.
   - **MCP service name:** Enter a name for the MCP service. The installation creates an underlying connection named `<mcp-service-name>_connection`.
   - **Host:** The host domain for this MCP server. This field might be pre-populated.
   - **Base path:** The base path for this MCP server. This field might be pre-populated.
4. Provide the credentials required by the listing's authentication type:

   - **Bearer token:** Enter your bearer token.
   - **OAuth User to Machine Per User:** Enter your client ID and client secret.
   - **OAuth Machine to Machine (Client Credentials):** Enter your client ID and client secret.
   - **Dynamic Client Registration:** You don't enter credentials during installation. After installation, authorize access from the MCP service page.

   Refer to the MCP server provider's documentation for instructions on obtaining credentials.
5. Click **Install**.

After installation completes, the MCP service details page opens. From this page, you can view the service and connection properties, authorize access when required, and grant other users access to the MCP server.

### Get access to third-party apps

Third-party apps in Marketplace are developed by other software vendors, consultants, and data sharing partners to share applications. After a vendor submits an app for upload to Marketplace, the app goes through a comprehensive security review process before it can be published on Marketplace.

Third-party apps run within your Azure Databricks environment and use your compute resources, so your data stays in your workspace.

The app you want to install might require notebook installation scripts to set up and configure resources and assets that it needs. Import the notebook into your workspace before installing the app. See [Get access to data products that are instantly available](#instant).

Note

If your workspace uses a Secure Egress Gateway or restricted egress network policies, the endpoints an app requires might be blocked. Work with your account admin to allowlist the necessary domains. See [Network policies](<../../19_Apps/networking/_index.md>).

To install and use third-party apps:

1. From the home page or on the Marketplace landing page, find and select the third-party app you want to install. They are grouped under **Apps**.
2. Click **Install** in the upper-right.
3. Read through and agree to any terms and conditions. Click **Continue**.
4. You are redirected to **Databricks Apps**.
5. Configure necessary app resources and grant permissions to necessary app scopes. App resources can include jobs, SQL warehouses, Unity Catalog data assets, and compute size.
6. Click **Next**.
7. Edit the app name, description, and usage policy if needed.
8. Click **Install**.

After the app is installed, you can find the app in **Databricks Apps** from the App switcher ![App icon.](<../../_media/appicon_0c97af_b070cd.svg>) or in Marketplace. Click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) the kebab menu then **Edit** in the upper-right to configure app settings.

When new versions are available, you receive a note to update them on the Databricks Apps page.
