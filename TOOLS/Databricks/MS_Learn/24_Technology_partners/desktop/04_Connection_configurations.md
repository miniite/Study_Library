---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/desktop/04_Connection_configurations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Power BI Desktop to Azure Databricks - Connection configurations

[← Connect to Azure Databricks manually](<03_Connect_to_Azure_Databricks_manual.md>) · [Troubleshoot SSL verification errors →](<05_Troubleshoot_SSL_verification_erro.md>) · section 4/5 of [Connect Power BI Desktop to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Connect Microsoft Power BI Desktop to Azure Databricks clusters and SQL warehouses using Partner Connect, a manual connection, or the OpenSharing connector.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Databricks Power BI connector supports the following additional connection configurations.

### Native SQL queries

The Databricks connector allows you to use native SQL queries for larger operations and compute intensive queries against a Databricks SQL warehouse in Power BI Desktop. This requires Power BI v2.112.603.0 or above (December 2022 release).

Do the following on Power BI Desktop to use native SQL queries:

1. From the **Get Data** menu, find the Azure Databricks datasource.
2. In the connection dialog, enter your catalog and database server details. These fields are required if you want to use native queries.
3. In **Native query**, enter the SQL query you want to submit.
4. After you authenticate, you can query.
5. To modify the query, use the Power BI Advanced Query Editor. Save your query if you make any changes.

### Automated HTTP proxy detection

Power BI Desktop version 2.104.941.0 and above (May 2022 release) has built-in support for detecting Windows system-wide HTTP proxy configuration.

Power BI Desktop can automatically detect and use your Windows system-wide HTTP proxy configuration.

If the proxy server does not provide a CRL distribution point (CDP), Power BI might show the following error message:

```
Details: "ODBC: ERROR [HY000] [Microsoft][DriverSupport] (1200)
-The revocation status of the certificate or one of the certificates in the certificate chain is unknown."
```

To fix this error, complete the following steps:

1. Create the file `C:\Program Files\Microsoft Power BI Desktop\bin\ODBC Drivers\Simba Spark ODBC Driver\microsoft.sparkodbc.ini` if it does not exist.
2. Add the following config to your `microsoft.sparkodbc.ini` file:

   ```ini
   [Driver]
   CheckCertRevocation=0
   ```
