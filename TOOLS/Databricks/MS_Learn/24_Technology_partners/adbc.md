---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/adbc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/adbc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure ADBC or ODBC driver for Power BI

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/adbc)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure whether Power BI connections to Azure Databricks use the Arrow Database Connectivity (ADBC) or ODBC driver, and switch existing connections between them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/adbc](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/adbc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Power BI connections to Azure Databricks use one of two drivers: Arrow Database Connectivity (ADBC) or Open Database Connectivity (ODBC). Arrow Database Connectivity (ADBC) is the default for all new Power BI connections created in the UI, but pre-existing connections continue to use ODBC unless you manually update them. This page explains how to switch a connection between the two drivers.

The [Arrow Database Connectivity (ADBC)](https://github.com/apache/arrow-adbc/blob/main/csharp/src/Drivers/Databricks/readme.md) driver is a modern, columnar API standard designed for analytical applications, enabling efficient data transfer between databases and client tools using the Apache Arrow format. For the latest updates to the ADBC driver, see the [changelog](https://github.com/apache/arrow-adbc/blob/main/CHANGELOG.md).

To use the ADBC driver, use Power BI Desktop 2.145.1105.0 or above.

Important

Databricks recommends switching from the legacy ODBC driver to ADBC. See Microsoft's documentation on the [Transition from ODBC to ADBC drivers](https://learn.microsoft.com/en-us/power-query/transition-to-adbc).

Note

You must use only one driver type per semantic model. Configure every Azure Databricks connection within a semantic model to either ADBC or ODBC.

## Switch existing connections to ADBC

Some existing Power BI connections continue to use the ODBC driver unless you manually update them. You can switch individual dashboards to use ADBC by editing the implementation.

To switch an existing connection to the ADBC driver for a specific dashboard:

1. Open the desired dashboard in Power BI.
2. Click **Transform Data**.
3. Click **Advanced Editor** in the **Query** option section.
4. Specify `Implementation="2.0"` to switch to the ADBC driver.

   ```
   let
       Source = Databricks.Catalogs("adb-<workspace-id>.<random-number>.azuredatabricks.net", "/sql/1.0/warehouses/<sql-warehouse-id>",
        [Catalog=null, Database=null, EnableAutomaticProxyDiscovery=null, Implementation="2.0"]),
       powerbi_Database = Source{[Name="powerbi",Kind="Database"]}[Data],
       default_Schema = powerbi_Database{[Name="default",Kind="Schema"]}[Data],
       dashboard_data_Table = default_Schema{[Name="dashboard_data",Kind="Table"]}[Data]
   in
       dashboard_data_Table
   ```

## Connect to a Lakehouse//RT warehouse

[Lakehouse//RT (Beta)](<../18_Compute/real_time/_index.md>) only accepts connections that use the [Statement Execution API](https://docs.databricks.com/api/statement-execution/v1/statement-execution), a REST-based execution path. It does not support the legacy Thrift protocol that the ODBC driver relies on, so you must use the ADBC driver.

Make sure you meet the following requirements when connecting from Power BI:

- For **Power BI Desktop**, connecting to Lakehouse//RT requires Power BI Desktop v2.156.951.0 (July 2026) or above.
- In the **Power BI service**, connecting directly to Lakehouse//RT doesn't work with either the **Databricks** or the **Azure Databricks** connector, because the service tests the connection over ODBC regardless of the driver you configure. Connect through an on-premises data gateway instead, following the steps below.

For the queries, table types, and Azure Databricks features that Lakehouse//RT supports, see [Lakehouse Real-Time](<../18_Compute/real_time/_index.md>).

### Create a new connection to Lakehouse//RT

To connect to a Lakehouse//RT warehouse:

1. Get the [Server hostname and HTTP Path](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) of your Lakehouse//RT warehouse.
2. Connect to the warehouse:
   - From **Power BI Desktop**, follow the [manual connection steps](<desktop/_index.md>).
   - From the **Power BI service**, a direct connection isn't supported. Create the connection on an [on-premises data gateway](https://learn.microsoft.com/en-us/power-bi/connect-data/service-gateway-onprem) and select **Skip test connection**.
3. Set both of the following options, under **Advanced options** in Power BI Desktop or in the gateway data source:
   - For **Implementation**, select **2.0 - ADBC**, which uses the ADBC driver.
   - For **Protocol**, select **REST(SEA)**, which routes queries through the Statement Execution API.

### Switch existing connections to Lakehouse//RT

To update an existing connection to use a Lakehouse//RT warehouse, edit the query to target that warehouse and use the ADBC driver with the REST protocol:

1. Open the desired dashboard in Power BI.
2. Click **Transform Data**.
3. Click **Advanced Editor** in the **Query** option section.
4. Set the warehouse HTTP path to your Lakehouse//RT warehouse, then specify `Implementation="2.0"` to use the ADBC driver and `Protocol="rest"` to route queries through the Statement Execution API.

   ```
   let
       Source = Databricks.Catalogs("<server-hostname>", "/sql/1.0/warehouses/<sql-warehouse-id>",
       // highlight-next-line
        [Catalog=null, Database=null, QueryTags=null, EnableAutomaticProxyDiscovery="enabled", Implementation="2.0", Protocol="rest"]),
       #"Navigation 1" = Source{[Name="<catalog>", Kind="Database"]}[Data],
       #"Navigation 2" = #"Navigation 1"{[Name="<schema>", Kind="Schema"]}[Data],
       #"Navigation 3" = #"Navigation 2"{[Name="<table>", Kind="Table"]}[Data]
   in
       #"Navigation 3"
   ```

## Switch back to ODBC

If you prefer to use ODBC instead of ADBC for new connections, you have two options:

- If you want to use the ODBC driver for a specific connection in Power BI Desktop or Power BI Service, select `default` as the **Implementation**.
- If you want to continue to use the ODBC driver for all new connections in Power BI, disable the ADBC feature preview to restore ODBC in Power BI Desktop.

To use the ODBC driver for all new connections:

1. On Power BI Desktop, click **File > Options and settings > Options**.
2. Click **Preview Feature**.
3. Clear **Use new Databricks connector implementations**.

If you want to configure a specific connection to use the ODBC driver, set `default` as the **Implementation**. See the steps outlined in [Switch existing connections to ADBC](#adbc).
