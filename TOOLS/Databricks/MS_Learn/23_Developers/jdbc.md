---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jdbc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Simba JDBC Driver (Legacy)

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect apps, tools, and SDKs to Azure Databricks using the Databricks JDBC Driver through JDBC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page applies to the Simba JDBC Driver (Legacy), versions below version 3. Databricks strongly recommends migrating to the [Databricks JDBC Driver](<jdbc_oss.md>) for JDBC connectivity. It includes improvements such as support for Unity Catalog metric views, transactions that span multiple SQL statements, stored procedures, faster large-result retrieval, and built-in client telemetry.

[Databricks JDBC](https://www.databricks.com/spark/jdbc-drivers-download), the first version of the driver, is a Simba driver developed by [insightsoftware](https://insightsoftware.com/simba/). Use it to connect apps, tools, clients, SDKs, and APIs to Azure Databricks through Java Database Connectivity (JDBC), an industry-standard specification for accessing database management systems.

This section supplements the information in the Databricks JDBC Driver Guide ([HTML](https://documentation.insightsoftware.com/simba-databricks-jdbc-driver-installation-and-configuration-guide/Content/JDBC/intro/intro.htm) or [PDF](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-jdbc-driver-install-and-configuration-guide.pdf)). The PDF is also included in your driver download's `docs` directory.

Note

Azure Databricks also provides an ODBC driver. See [Databricks ODBC Driver](<odbc.md>).

## Process overview

The process for using the JDBC driver includes the following steps:

1. Download and reference the JDBC driver, depending on your target operating system. See [Download and reference the Databricks JDBC Driver (Simba)](<download_7240b6.md>).
2. Configure connection settings for authentication, compute resources (cluster or SQL warehouse), and driver capabilities. Set these as a connection URL or connection properties based on your tool's requirements. See:
   - [Authentication settings](<authentication_0641b1/_index.md>)
   - [Compute settings](<compute_1b02e7.md>)
   - [Driver capability settings](<capability_6cf116.md>)
3. Use your connection URL or collection of connection properties with your target app, tool, client, SDK, or API. See [Technology partners](<../24_Technology_partners/integrations.md>) or your provider's documentation.

## Additional resources

- [Download and reference the Databricks JDBC Driver (Simba)](<download_7240b6.md>)
- [Authentication settings for the Databricks JDBC Driver (Simba)](<authentication_0641b1/_index.md>)
- [Compute settings for the Databricks JDBC Driver (Simba)](<compute_1b02e7.md>)
- [Technology partners](<../24_Technology_partners/integrations.md>)
- [DataGrip integration with Azure Databricks](<datagrip.md>)
- [DBeaver integration with Azure Databricks](<dbeaver.md>)
- [Connect to SQL Workbench/J](https://learn.microsoft.com/en-us/azure/databricks/archive/partners/workbenchj)

- [Connect to Qlik Replicate](<../24_Technology_partners/qlik.md>)

- [Connect to StreamSets](<../24_Technology_partners/streamsets.md>)
- [Connect to MicroStrategy](<../24_Technology_partners/microstrategy.md>)
