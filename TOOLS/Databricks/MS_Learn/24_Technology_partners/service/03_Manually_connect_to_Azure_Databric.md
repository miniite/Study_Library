---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/service/03_Manually_connect_to_Azure_Databric"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Publish to the Power BI service from Azure Databricks - Manually connect to Azure Databricks as a data source

[← Publish Azure Databricks tables to a Power BI semantic model](<02_Publish_Azure_Databricks_tables_to.md>) · [Grant permissions when Admin consent is disabled →](<04_Grant_permissions_when_Admin_conse.md>) · section 3/6 of [Publish to the Power BI service from Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Publish Azure Databricks tables and schemas to Power BI semantic models from the Azure Databricks UI, or manually connect to Azure Databricks as a Power BI data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Instead of using the Databricks UI to publish to a Power BI semantic model, you can manually connect to Azure Databricks as a data source from Power BI service.

1. From the Power BI service sidebar, click **Create**.
2. Click **Get Data**.
3. Search for and select the "Databricks" tile.
4. Enter your Databricks SQL warehouse **Server Hostname** and **HTTP Path**.
5. Optionally, specify **Advanced options** configurations.

   Connecting directly to a Lakehouse//RT warehouse from the Power BI service isn't supported. Instead, connect through an on-premises data gateway, see [Connect to a Lakehouse//RT warehouse](<../adbc.md#real-time>).
6. Make sure to set a unique **Connection name**.
7. Choose your authentication type:

   - **Databricks Client Credentials**: Authenticate with a Azure Databricks service principal (machine-to-machine OAuth). Enter the service principal's client ID and client secret. See [Configure service principals on Azure Databricks for Power BI](<../m2m.md>).
   - **Personal Access Token**: Enter your Azure Databricks personal access token.
   - **Azure Active Directory**: Click **Sign in** to authenticate with your Microsoft Entra ID account.
   - **Service Principal**: Authenticate with a Microsoft Entra ID service principal. Enter the service principal credentials.
8. Select a **Privacy Level**.
9. Choose if this connection can be used with on-premise data gateways and VNet data gateways.
10. Click **Next** to create your connection.
11. Select which tables to import to your Power BI reports.

### Features and notes

- When publishing a schema containing multiple tables, all tables with columns are published. Tables with no columns are not published.
- Comments on a table's columns in Azure Databricks are copied to the descriptions of corresponding columns in Power BI.
- Foreign key relationships are preserved in the published dataset. However, Power BI only supports one active relationship path between any two tables. When multiple paths are present in the schema in Azure Databricks, some of the corresponding relationships in Power BI are set to inactive. You can later change which relationships are active or inactive in the data model view in Power BI.
- When using OAuth or an on-premises data gateway, credentials might need to be configured under “Data source credentials” on the Power BI dataset settings page.

- Currently, users can only publish directly to Power BI workspaces in their home tenant. Publishing in tenants where they are guest users is not supported.
