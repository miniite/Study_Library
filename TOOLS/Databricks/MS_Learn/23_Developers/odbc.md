---
id: "TOOLS/Databricks/MS_Learn/23_Developers/odbc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks ODBC Driver

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to get started with the Databricks ODBC Driver, which enables you to connect participating apps, tools, and SDKs to Azure Databricks through ODBC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

As of February 2026, the ODBC driver was renamed from Simba Spark ODBC Driver to Databricks ODBC Driver. Databricks is no longer distributing new versions of the legacy Simba driver, but existing versions remain supported for two years. Databricks recommends migrating to the Databricks ODBC Driver.

- [Migration guide](<migration.md>)
- [Legacy driver archive](https://www.databricks.com/spark/odbc-drivers-archive)

Azure Databricks provides an [ODBC driver](https://www.databricks.com/spark/odbc-drivers-download), which enables you to connect participating apps, tools, clients, SDKs, and APIs to Azure Databricks through Open Database Connectivity (ODBC), an industry-standard specification for accessing database management systems.

This page and its related pages supplement the information in the Databricks ODBC Driver Guide ([HTML](https://documentation.insightsoftware.com/simba-databricks-odbc-installation-guide/Content/ODBC/db/intro.htm) or [PDF](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-odbc-connector-install-and-configuration-guide.pdf)). The PDF is also included in your driver download's `docs` directory.

For information about the Databricks OSS ODBC Driver, which supports Lakehouse//RT warehouses, see [Databricks OSS ODBC Driver](<odbc_oss.md>).

Note

Azure Databricks also provides a JDBC driver. See [Databricks JDBC Driver](<jdbc_oss.md>).

## Use the ODBC driver

The process for using the ODBC driver is as follows:

1. Download and install the ODBC driver, depending on your target operating system. See [Download and install the Databricks ODBC Driver](<download.md>).
2. Gather configuration settings to connect to your target Azure Databricks compute resource (an Azure Databricks cluster or a Databricks SQL warehouse), using your target Azure Databricks authentication type and any special or advanced driver capabilities. See:

   - [Compute settings for the Databricks ODBC Driver](<compute.md>)
   - [Authentication settings for the Databricks ODBC Driver](<authentication_fdbf89/_index.md>)
   - [Driver capability settings for the Databricks ODBC Driver](<capability.md>)
3. Store your gathered configuration settings as an ODBC Data Source Name (DSN) or as a DSN-less connection string, as follows:

   - To create a DSN, see [Create an ODBC DSN for the Databricks ODBC Driver](<dsn.md>).
   - To create a DSN-less connection string, see [Create an ODBC DSN-less connection string for the Databricks ODBC Driver](<dsn_less.md>).

   Whether you use a DSN or DSN-less connection string depends on the requirements for your target app, tool, client, SDK, or API.
4. To use your DSN or DSN-less connection string with your target app, tool, client, SDK, or API, see [Technology partners](<../24_Technology_partners/integrations.md>) or your provider's documentation.

## Additional resources

- [Databricks SQL Connector for Python](<python_sql_connector/_index.md>)
- [Connect Python and pyodbc to Azure Databricks](<pyodbc/_index.md>)
- [Connect Tableau and Azure Databricks](<../24_Technology_partners/tableau/_index.md>)
- [Power BI with Azure Databricks](<../24_Technology_partners/power_bi.md>)
