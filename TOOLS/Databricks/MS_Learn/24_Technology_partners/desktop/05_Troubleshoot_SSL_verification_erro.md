---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/desktop/05_Troubleshoot_SSL_verification_erro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Power BI Desktop to Azure Databricks - Troubleshoot SSL verification errors

[← Connection configurations](<04_Connection_configurations.md>) · [overview ↑](<_index.md>) · section 5/5 of [Connect Power BI Desktop to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Connect Microsoft Power BI Desktop to Azure Databricks clusters and SQL warehouses using Partner Connect, a manual connection, or the OpenSharing connector.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When connecting Power BI Desktop to Azure Databricks over private network connections, you might encounter SSL certificate verification errors. This occurs when certificate revocation list (CRL) checks fail due to network restrictions.

### Disable certificate revocation checking

Power BI Desktop verifies SSL certificates by checking certificate revocation lists hosted by certificate authorities. Even when using private connections to Azure Databricks, the Power BI ODBC driver attempts to verify certificate validity. These CRL checks use public internet endpoints that might be blocked by firewalls or network security policies.

Disable the certificate revocation check by setting the configuration `CheckCertRevocation=0` to the `microsoft.sparkodbc.ini` file. This allows the ODBC driver to reach the server. For more information, see [Power BI proxy and SSL configuration](https://kb.databricks.com/bi/powerbi-proxy-ssl-configuration).

### Allow certificate authority endpoints

If you use firewalls or network security policies that restrict outbound traffic, allow access to certificate authority endpoints to enable CRL checks. Azure Databricks SSL certificates use DigiCert as the certificate authority, so enabling traffic to DigiCert endpoints is required for proper CRL validation.

Add the `*.digicert.com` rule to your firewall to connect to Azure Databricks from Power BI Desktop.

## Limitations

- The Azure Databricks connector supports [web proxy](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-troubleshooting-sign-in#using-default-system-credentials-for-web-proxy). However, automatic proxy settings defined in `.pac` files aren't supported.
- In the Azure Databricks connector, the `Databricks.Query` data source is not supported in combination with DirectQuery mode.

- The data that loads using the OpenSharing connector must fit into your machine's local memory. To ensure this, the connector limits the number of imported rows to the **Row Limit** that was set during the initial connection setup. See [Power BI: Read shared data](<../../10_Data_sharing/read_data_open/_index.md>).

## Additional resources

- [Support](https://powerbi.microsoft.com/support/)
- [Power BI cheat sheet](<../power_bi_f0c200.md>)

- [Power Query documentation](https://learn.microsoft.com/en-us/power-query/connectors/databricks-azure)

- [BI serving cheat sheet](https://learn.microsoft.com/en-us/azure/databricks/cheat-sheet/bi-serving)
- [SQL warehouse settings for BI workloads](<../../18_Compute/bi_workload_settings.md>)
