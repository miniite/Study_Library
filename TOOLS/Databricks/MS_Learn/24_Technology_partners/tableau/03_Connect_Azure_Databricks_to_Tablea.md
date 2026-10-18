---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/tableau/03_Connect_Azure_Databricks_to_Tablea"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Tableau and Azure Databricks - Connect Azure Databricks to Tableau Desktop using Partner Connect

[← General requirements to connect Tableau and Azure Databricks](<02_General_requirements_to_connect_Ta.md>) · [Publish and refresh a workbook on Tableau Cloud from Tableau Desktop →](<04_Publish_and_refresh_a_workbook_on.md>) · section 3/6 of [Connect Tableau and Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use Partner Connect to connect from Azure Databricks to Tableau Desktop and how to connect from Tableau Desktop or Tableau Cloud to Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use Partner Connect to connect a compute resource or SQL warehouse with Tableau Desktop in just a few clicks.

1. Make sure your Azure Databricks account, workspace, and the signed-in user all meet the [requirements](<../partner_connect.md#requirements>) for Partner Connect.
2. In the sidebar, click ![Marketplace icon](<../../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. In **Partner Connect integrations**, click **View all**.
4. Click the **Tableau** tile.
5. In the **Connect to partner** dialog, for **Compute**, choose the name of the Azure Databricks compute resource that you want to connect.
6. Choose **Download connection file**.
7. Open the downloaded connection file, which starts Tableau Desktop.
8. In Tableau Desktop, select your authentication method and enter the information requested (if any).

## Connect Tableau Desktop to Azure Databricks

Follow these instructions to connect from Tableau Desktop to a compute resource or SQL warehouse.

Note

To connect faster with Tableau Desktop, use Partner Connect.

1. Start Tableau Desktop.
2. Click **File > New**.
3. On the **Data** tab, click **Connect to Data**.
4. In the list of connectors, click **Databricks**.
5. Enter the **Server Hostname** and **HTTP Path**.
6. Select your authentication method and enter the information requested (if any).

If Unity Catalog is enabled for your workspace, additionally set the default catalog. In the **Advanced** tab, for **Connection properties**, add `Catalog=<catalog-name>`. To change the default catalog, in the **Initial SQL** tab, enter `USE CATALOG <catalog-name>`.

## Connect Tableau Cloud to Azure Databricks

Follow these instructions to connect to a compute resource or SQL warehouse from Tableau Cloud.

1. Start a new workbook
2. On the menu bar, click **Data** > **New Data Source**.
3. On the Connect to Data page, click **Connectors** > **Databricks**.
4. On the Azure Databricks page, input the **Server Hostname** and **HTTP Path** values.
5. Select your authentication method and enter the information requested (if any).
6. Click **Sign In**.

## Tableau Server on Linux

Edit `/etc/odbcinst.ini` to include the following:

```
[Simba Spark ODBC Driver 64-bit]
Description=Simba Spark ODBC Driver (64-bit)
Driver=/opt/simba/spark/lib/64/libsparkodbc_sb64.so
```

Note

Tableau Server on Linux recommends 64-bit processing architecture.
