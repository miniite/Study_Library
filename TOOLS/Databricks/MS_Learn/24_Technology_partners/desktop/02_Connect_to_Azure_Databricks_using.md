---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/desktop/02_Connect_to_Azure_Databricks_using"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Power BI Desktop to Azure Databricks - Connect to Azure Databricks using Partner Connect

[← Requirements](<01_Requirements.md>) · [Connect to Azure Databricks manually →](<03_Connect_to_Azure_Databricks_manual.md>) · section 2/5 of [Connect Power BI Desktop to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Connect Microsoft Power BI Desktop to Azure Databricks clusters and SQL warehouses using Partner Connect, a manual connection, or the OpenSharing connector.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use Partner Connect to connect to a cluster or SQL warehouse from Power BI Desktop.

1. Make sure your Azure Databricks account, workspace, and the signed-in user meet the [requirements](<../partner_connect.md#requirements>) for Partner Connect.
2. In the sidebar, click ![Marketplace icon](<../../_media/marketplace_7a0066_c4e1d7.png>) **Marketplace**.
3. In **Partner Connect integrations**, search for and click the **Power BI** tile.
4. In the **Connect to partner** dialog, for **Compute**, choose the name of the Azure Databricks compute resource that you want to connect.
5. Choose **Download connection file**.
6. Open the downloaded connection file, which starts Power BI Desktop.
7. In Power BI Desktop, if prompted, enter your authentication credentials:

   - **Client credentials**: Use for M2M OAuth. Enter the client ID and client secret of your service principal.
   - **Personal Access Token**: Enter your Azure Databricks personal access token.
   - **Microsoft Entra ID**: Click **Sign in** and then follow the on-screen instructions.
8. Click **Connect**.
9. Select the Azure Databricks data to query from the Power BI **Navigator**.

   ![Power BI Navigator](<../../_media/power_bi_navigator_4fc594_22d2d2.png>)
