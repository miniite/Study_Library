---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/stardog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/semantic-layer/stardog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Stardog

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/semantic-layer/stardog)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Stardog, which provides a flexible semantic data layer designed to answer complex queries across data silos.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/semantic-layer/stardog](https://learn.microsoft.com/en-us/azure/databricks/partners/semantic-layer/stardog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Stardog Enterprise Knowledge Graph Platform provides a foundation for a flexible semantic data layer designed to answer complex queries across data silos.

You can integrate your Databricks SQL warehouses (formerly Databricks SQL endpoints) and Azure Databricks clusters with Stardog.

## Connect to Stardog using Partner Connect

Note

Partner Connect only supports integrating SQL warehouses with Stardog. To integrate a cluster with Stardog, connect to Stardog manually.

To connect to Stardog using Partner Connect, do the following:

1. [Connect to semantic layer partners using Partner Connect](<semantic_layer.md>).
2. In your Stardog account, follow the prompt to update your Stardog profile. Check the boxes to agree to the Stardog terms of use and privacy policy, then click **Update**.
3. Click **Get a Stardog Cloud Instance**.
4. Click **Start Free**, check the box to agree to the Stardog terms of service, then click **Checkout**.
5. Under **Action**, click the kebab menu ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>), then click **Create datasource**.

   The **Manage Databricks Datasource** dialog opens.
6. Optionally edit the data source name, then click **Create Datasource**.

   You can find videos about how to use starter kits with sample data in your Stardog account, or you can click your Azure Databricks connection to access [Stardog applications](https://docs.stardog.com/stardog-applications/) to start modeling your data.

## Connect to Stardog manually

This section describes how to connect to Stardog manually.

Note

You can use Partner Connect to simplify the connection experience for a SQL warehouse.

### Requirements

Before you connect to Stardog manually, you need the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Steps to connect

To connect to Stardog manually, do the following:

1. [Create](https://www.stardog.com/stardog-cloud/) a Stardog account.
2. In your Stardog account, follow the prompt to update your Stardog profile. Check the boxes to agree to the Stardog terms of use and privacy policy, then click **Update**.
3. Follow the prompt to verify your email address.
4. Click **Get a Stardog Cloud Instance**.
5. Click **Start Free**, check the box to agree to the Stardog terms of service, then click **Checkout**.
6. Click your Azure Databricks connection.
7. Click **Stardog Studio**.

   Stardog Studio opens in a new tab.
8. Click **Data**.
9. Click **+ Data source**.
10. In the **Add Data Source** dialog box, enter a name for your data source.
11. For **Data Source Type**, select **Databricks and Spark SQL** from the drop-down list.
12. For **JDBC Connection URL**, enter the connection details from the requirements.
13. For **JDBC Username**, enter `token`.
14. For **JDBC Password**, enter the personal access token from the requirements.
15. For **JDBC Driver Class**, enter `com.simba.spark.jdbc.Driver`.
16. Click **Add**.

## Next steps

1. Create Knowledge Graph models in [Stardog Designer](https://docs.stardog.com/stardog-applications/designer/).
2. Visualize models in [Stardog Explorer](https://docs.stardog.com/stardog-applications/explorer/).

## Additional resources

Explore the following Stardog resources:

- [Website](https://www.stardog.com/)
- [Documentation](https://docs.stardog.com/)
- [Getting support](https://docs.stardog.com/getting-support/)
- [Community](https://community.stardog.com/)
