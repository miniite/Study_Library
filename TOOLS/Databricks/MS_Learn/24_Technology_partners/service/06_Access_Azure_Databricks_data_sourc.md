---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/service/06_Access_Azure_Databricks_data_sourc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Publish to the Power BI service from Azure Databricks - Access Azure Databricks data source using the Power BI service

[← Set up M2M OAuth](<05_Set_up_M2M_OAuth.md>) · [overview ↑](<_index.md>) · section 6/6 of [Publish to the Power BI service from Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Publish Azure Databricks tables and schemas to Power BI semantic models from the Azure Databricks UI, or manually connect to Azure Databricks as a Power BI data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you publish a report to the Power BI service, you connect to Azure Databricks using a personal access token.

In the Power BI service, you can also enable single sign on (SSO) so that users can access reports built using DirectQuery storage mode by passing their Microsoft Entra ID credentials to Azure Databricks.

1. Publish your Power BI report from Power BI Desktop to the Power BI service.
2. Enable single sign on (SSO) access to the report and underlying data source.

   1. Go to the underlying Azure Databricks dataset for the report in the Power BI service, expand **Data source credentials**, and click **Edit credentials**.
   2. On the configuration dialog, select **Report viewers can only access this data source with their own Power BI identities using Direct Query** and click **Sign in**.

   ![Enable SSO for Databricks data access](<../../_media/enable_sso_0c99e9_841b0c.png>)

   With this option selected, access to the data source is handled using DirectQuery and managed using the Microsoft Entra ID identity of the user who is accessing the report. If you don't select this option, only you, as the user who published the report, have access to the Azure Databricks data source.

## Additional resources

- [Troubleshoot publishing to Power BI](<../troubleshooting.md>)
- [Support](https://powerbi.microsoft.com/support/)
- [Power BI cheat sheet](<../power_bi_f0c200.md>)

- [Power Query documentation](https://learn.microsoft.com/en-us/power-query/connectors/databricks-azure)

- [BI serving cheat sheet](https://learn.microsoft.com/en-us/azure/databricks/cheat-sheet/bi-serving)
- [SQL warehouse settings for BI workloads](<../../18_Compute/bi_workload_settings.md>)
