---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/desktop/03_Connect_to_Azure_Databricks_manual"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Power BI Desktop to Azure Databricks - Connect to Azure Databricks manually

[← Connect to Azure Databricks using Partner Connect](<02_Connect_to_Azure_Databricks_using.md>) · [Connection configurations →](<04_Connection_configurations.md>) · section 3/5 of [Connect Power BI Desktop to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Connect Microsoft Power BI Desktop to Azure Databricks clusters and SQL warehouses using Partner Connect, a manual connection, or the OpenSharing connector.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these instructions, depending on your chosen authentication method, to connect to a cluster or SQL warehouse with Power BI Desktop. Databricks SQL warehouses are recommended when using Power BI in **DirectQuery** mode.

Note

To connect faster with Power BI Desktop, use Partner Connect.

1. Get the [Server hostname and HTTP Path](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) of your Databricks SQL warehouse.
2. Start Power BI Desktop.
3. Click **Get data** or **File > Get data**.
4. Click **Get data to get started**.
5. Search for **Databricks**, then click the connector **Azure Databricks**.
6. Click **Connect**.
7. Enter the **Server Hostname** and **HTTP Path**.
8. Optionally, specify **Advanced options** configurations.

   You can connect to a Lakehouse//RT warehouse. See [Connect to a Lakehouse//RT warehouse](<../adbc.md#real-time>).
9. Select your **Data Connectivity mode**. For information about the difference between **Import** and **DirectQuery**, see [Use DirectQuery in Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-use-directquery).
10. Click **OK**.
11. Select your authentication method:

    - **Personal Access Token**: Enter your Azure Databricks personal access token.
    - **Microsoft Entra ID**: Click **Sign in** and then follow the on-screen instructions.
    - **Client credentials**: Use if authenticating with service principals. Enter the client ID and client secret of your service principal.
12. Click **Connect**.
13. Select the Azure Databricks data to query from the Power BI **Navigator**.

    ![Power BI Navigator](<../../_media/power_bi_navigator_4fc594_22d2d2.png>)

## Power BI OpenSharing connector

The Power BI OpenSharing connector allows users to discover, analyze, and visualize datasets shared with them through the [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>) open protocol. The protocol enables secure exchange of datasets across products and platforms by leveraging REST and cloud storage. This method only supports **Import** mode and allows you to share data with users not on Azure Databricks.

For connection instructions, see [Power BI: Read shared data](<../../10_Data_sharing/read_data_open/_index.md>).
