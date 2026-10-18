---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/service/05_Set_up_M2M_OAuth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Publish to the Power BI service from Azure Databricks - Set up M2M OAuth

[← Grant permissions when Admin consent is disabled](<04_Grant_permissions_when_Admin_conse.md>) · [Access Azure Databricks data source using the Power BI service →](<06_Access_Azure_Databricks_data_sourc.md>) · section 5/6 of [Publish to the Power BI service from Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Publish Azure Databricks tables and schemas to Power BI semantic models from the Azure Databricks UI, or manually connect to Azure Databricks as a Power BI data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you publish to the Power BI service from Azure Databricks, you can configure M2M OAuth on the Power BI service. Make sure you have a service principal set up on Azure Databricks. See [Configure service principals on Azure Databricks for Power BI](<../m2m.md>).

Important

If you use an Microsoft Entra ID managed service principal, any workflow that runs longer than 1 hour fails.

You can configure M2M OAuth from a semantic model or a service gateway.

### Use a semantic model for M2M OAuth

Configure your Azure Databricks connection for M2M OAuth on the Power BI service using a semantic model. For more about semantic models, see [Semantic models in the Power BI service](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-understand).

To configure credentials:

1. In Power BI, navigate to the workspace that contains the semantic model.
2. Click **More options (horizontal kebab menu) > Settings**.
3. Navigate to **Data source credentials** and click **Edit Credentials**.
4. In **Authentication method**, choose **Basic**.
5. In **User name**, enter your service principal application ID.
6. In **Password**, enter your service principal secret.
7. Select the appropriate privacy level setting for your data source.
8. If you want to enable SSO, enable the last option.
9. Click **Sign in**.

### Use a service gateway for M2M OAuth

You can configure your Azure Databricks connection for M2M OAuth on the Power BI service from a Power BI VNet or on-premises data gateway. Databricks client credentials for an on-premises gateway require Power BI gateway v3000.270.10 or above. For more about Power BI gateways, see [the official Microsoft site](https://www.microsoft.com/en-us/power-platform/products/power-bi/gateway).

Power BI does not fully support VNet data gateways in its REST APIs. Therefore, you must manually update data source connections to use **Databricks Client Credentials** in the UI.

To configure credentials:

1. In Power BI, click the gear icon in the upper-right to access settings.
2. Click **Manage connections and gateways**.
3. Click **+ New** to create a new connection.
4. Select either **On-premises** or **Virtual network**. The required credentials are the same for both gateways.
5. In **Gateway cluster name**, select your appropriate gateway.
6. In **Connection name**, enter your connection name.
7. In **Connection type**, select **Azure Databricks**.
8. In **Server Hostname**, enter the Azure Databricks SQL warehouse hostname.
9. In **HTTP Path**, enter the SQL warehouse HTTP path.
10. Under **Authentication**, specify your authentication credentials.
    1. In **Authentication method**, select **Databricks Client Credentials**.
    2. In **Databricks Client ID**, enter your service principal Client ID.
    3. In **Databricks Client Secret**, enter the service principal client secret.
11. In **Privacy level**, select **Organizational**.
12. Click **Create**.
