---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/qlik_sense"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/qlik-sense"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Qlik Sense

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/qlik-sense)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Qlik Sense so you can make data-driven decisions and take action.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/qlik-sense](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/qlik-sense); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Qlik Sense delivers best-in-class cloud analytics that help people of all skill levels to make data-driven decisions and take action.

This article describes how to use Qlik Sense with an Azure Databricks cluster or a Databricks SQL warehouse (formerly Databricks SQL endpoint) to analyze data in Delta Lake.

Note

For information about Qlik Replicate, a solution that helps you pull data from multiple data sources (Oracle, Microsoft SQL Server, SAP, mainframe, and more) into Delta Lake, see [Connect to Qlik Replicate](<qlik.md>).

## Connect to Qlik Sense using Partner Connect

Note

Partner Connect only supports SQL warehouses for Qlik Sense. To connect a cluster to Qlik Sense, connect to Qlik Sense manually.

To connect to Qlik Sense using Partner Connect, do the following:

1. [Connect to BI partners using Partner Connect](<bi.md>).
2. On the **Qlik Sense Databricks Connect** page, click the **Sign up here** link.
3. Follow the on-screen instructions to create a Qlik account and start your free Qlik Sense trial, then return to the **Qlik Sense Databricks Connect** page.
4. Enter your Qlik Sense tenant URL.
5. Click the **Click here** link.

   A new tab opens in your browser that displays the Qlik Sense API Access Key Help page.
6. Follow the instructions to generate an API key for your Qlik Sense tenant, then return to the **Qlik Sense Databricks Connect**.
7. Enter your Qlik Sense Tenant API key, then click **Submit**.

   The Qlik Management Console displays.

## Connect to Qlik Sense manually

This section describes how to connect to Qlik Sense manually.

### Requirements

Before you connect to Qlik Sense manually, you must have the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Steps to connect

To connect to Qlik Sense manually, do the following:

1. Sign in to the Qlik Sense app or website for your organization.
2. Do one of the following:
   - If you have an existing app that you want to use, click the app's tile on the home page to open it.
   - If you do not have an existing app, click **Add new > New analytics app**, and follow the on-screen directions to finish creating the app and to open it.
3. With the app open, click **Prepare > Data manager**.
4. Click **Add data > Files and other sources**.
5. For **Connect to a new data source**, click **Databricks**.
6. In the **Create new connection (Databricks)** dialog, enter the following information:
   1. For **Host name**, enter the **Server Hostname** value.
   2. For **Port**, enter the **Port** value.
   3. For **Database name**, enter the name of the database that you want to use.
   4. For **HTTP Path**, enter the **HTTP Path** value.
   5. In **Credentials**, for **User name**, enter the word `token`.
   6. For **Password**, enter the token.
   7. For **SSL Options**, select the boxes **Enable SSL**, **Allow Self-signed Server Certificate**, **Allow Common Name Host Name Mismatch**, and **Use System Trust Store**.
   8. For **Name**, enter a name for this connection, or leave the default name.
   9. You can leave the rest of the settings in this dialog with their default settings.
7. Click **Test connection**.
8. After the connection succeeds, click **Create**.
9. Follow the on-screen directions to add tables to your connection and to filter the tables' data.
10. Click **Next**.
11. Follow the on-screen directions to analyze your data with [sheets](https://help.qlik.com/en-us/cloud-services/Subsystems/Hub/Content/Sense_Hub/Sheets/working-with-sheets.htm), [visualizations](https://help.qlik.com/en-us/cloud-services/Subsystems/Hub/Content/Sense_Hub/Visualizations/visualizations.htm), and other [data analytics and visualization resources](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Introduction/creating-analytics-and-visualizing-data.htm).

## Additional resources

To continue using Qlik Sense, see the following resources:

- [Qlik Sense](https://www.qlik.com/products/qlik-sense)
- [Qlik Sense demos](https://demos.qlik.com/qliksense)
- [Qlik help videos](https://www.youtube.com/channel/UCFxZPr8pHfZS0n3jxx74rpA)
- [Qlik Sense for developers help](https://qlik.dev/)
- [Qlik support services and resources](https://community.qlik.com/t5/Support/ct-p/qlikSupport)
- [Contact Qlik](https://www.qlik.com/contact)
- [Support](https://support.qlik.com/)
