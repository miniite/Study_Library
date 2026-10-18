---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/power_bi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Power BI with Azure Databricks

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect Microsoft Power BI to Azure Databricks to publish data, connect Power BI Desktop, and orchestrate semantic model refreshes with a Power BI task.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Microsoft Power BI is a business analytics service that provides interactive visualizations with self-service business intelligence capabilities. When you integrate Power BI with Azure Databricks, you bring scalable data processing and high-performance analytics to all business users, enabling them to create rich reports and dashboards without depending on IT staff or database administrators.

The integration allows you to publish data sets directly from Azure Databricks, connect Power BI Desktop to your Azure Databricks clusters and Databricks SQL warehouses, and configure secure authentication methods for enterprise deployments.

For guidance on how to best set up your dashboards and data, see [Power BI cheat sheet](<power_bi_f0c200.md>).

## Connect to Power BI

There are multiple ways to connect to Azure Databricks from Power BI.

| Power BI platform | Description |
| --- | --- |
| [Power BI Desktop](<desktop/_index.md>) | Connect Power BI Desktop to Azure Databricks clusters and SQL warehouses using Partner Connect or manual configuration. |
| [Power BI service](<service/_index.md>) | Publish data from Azure Databricks to the Power BI service. |

If you want to use a [Power BI task](<../07_Data_Engineering/powerbi/_index.md>) to orchestrate your Power BI semantic models automatically, you must create a [Power BI connection in Unity Catalog](<uc_connect.md>) first.

Note

If you have Assume permission on a role, you can authorize your OAuth connection as that role. Power BI then runs all queries as the role. See [Third-party BI tools](<../26_Security_compliance/switch_roles.md#bi-tools>).

## Additional connection setup options

There are additional setup options when connecting to Azure Databricks from Power BI.

Warning

Microsoft has removed the **Metric View BI Compatibility Mode** option from the Azure Databricks connector for Power BI. This connector option allowed Power BI to query Unity Catalog metric views, and reports that use it no longer function.

To query metric views from Power BI, use the connector's **Native query** option with the `MEASURE()` function in DirectQuery mode. See [Native SQL queries](<desktop/04_Connection_configurations.md#native-sql-queries>) and [Use metric views with external BI tools](<../27_Unity_Catalog/bi_tools.md>). You can also use Azure Databricks [AI/BI dashboards](<../16_Business_intelligence/dashboards.md>), which work natively with metric views.

To request restored support for Azure Databricks metric views in the Power BI connector, vote and provide feedback on the [Fabric Ideas community post](https://community.fabric.microsoft.com/t5/Fabric-Ideas/Enable-native-Power-BI-integration-with-Databricks-Metric-View/idi-p/4823684).

| Setup option | Description |
| --- | --- |
| [Configure service principals on Azure Databricks for Power BI](<m2m.md>) | Set up a service principal for machine-to-machine (M2M) OAuth before connecting to Azure Databricks from Power BI. |
| [Configure ADBC or ODBC driver for Power BI](<adbc.md>) | Switch from the ODBC driver to the Arrow Database Connectivity (ADBC) driver when connecting to Azure Databricks from Power BI. Also required to connect to a Lakehouse//RT warehouse. |
| [Use BI compatibility mode to query metric views](<bi_metric_view/_index.md>) | Enable BI compatibility mode to query Unity Catalog metric views from BI tools that can't pass custom SQL to Azure Databricks. |
