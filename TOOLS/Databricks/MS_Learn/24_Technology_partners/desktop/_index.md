---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/desktop"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Power BI Desktop to Azure Databricks

**Learn page, split into 5 sections** · `integration` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect Microsoft Power BI Desktop to Azure Databricks clusters and SQL warehouses using Partner Connect, a manual connection, or the OpenSharing connector.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Connect to Azure Databricks from [Microsoft Power BI Desktop](https://powerbi.microsoft.com), a Windows application for building interactive reports and dashboards. This page covers the connection methods, authentication options, and connector configurations for querying Azure Databricks clusters and Databricks SQL warehouses from Power BI Desktop.

When you use Azure Databricks as a data source with Power BI, you extend the performance and capabilities of Azure Databricks beyond data scientists and data engineers to all business users.

You can connect Power BI Desktop to Azure Databricks clusters and Databricks SQL warehouses. You can also publish Power BI reports to the Power BI service and enable users to access the underlying Azure Databricks data using single sign-on (SSO), passing along the same Microsoft Entra ID credentials they use to access the report.

Choose from one of the following methods to connect to Azure Databricks from Power BI Desktop:

- [Connect to Azure Databricks using Partner Connect](#connect-with-partner-connect)
- [Connect to Azure Databricks manually](#manual-connection)
- [Power BI OpenSharing connector](#power-bi-delta-sharing-connector)

If you want to publish data from Azure Databricks to the Power BI service, see [Publish to the Power BI service from Azure Databricks](<../service/_index.md>).

Note

The Azure Databricks connector for Power BI supports the [Arrow Database Connectivity (ADBC)](https://github.com/apache/arrow-adbc/blob/main/csharp/src/Drivers/Databricks/readme.md) driver. Learn more [here](<../adbc.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Connect to Azure Databricks using Partner Connect](<02_Connect_to_Azure_Databricks_using.md>)
3. [Connect to Azure Databricks manually](<03_Connect_to_Azure_Databricks_manual.md>)
4. [Connection configurations](<04_Connection_configurations.md>)
5. [Troubleshoot SSL verification errors](<05_Troubleshoot_SSL_verification_erro.md>)
