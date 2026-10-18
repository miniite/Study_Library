---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/tableau/04_Publish_and_refresh_a_workbook_on"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Tableau and Azure Databricks - Publish and refresh a workbook on Tableau Cloud from Tableau Desktop

[← Connect Azure Databricks to Tableau Desktop using Partner Connect](<03_Connect_Azure_Databricks_to_Tablea.md>) · [Best practices and troubleshooting →](<05_Best_practices_and_troubleshooting.md>) · section 4/6 of [Connect Tableau and Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use Partner Connect to connect from Azure Databricks to Tableau Desktop and how to connect from Tableau Desktop or Tableau Cloud to Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows how to publish a workbook from Tableau Desktop to [Tableau Cloud](https://www.tableau.com/products/cloud-bi) and keep it updated when the data source changes. You need a [workbook](https://help.tableau.com/current/pro/desktop/en-us/environ_workbooksandsheets_workbooks.htm) in Tableau Desktop and a [Tableau Cloud](https://www.tableau.com/tableau-login-hub) account.

1. Extract the workbook's data from Tableau Desktop: in Tableau Desktop, with the workbook that you want to publish displayed, click **Data >** `<data-source-name>` **> Extract Data**.
2. In the **Extract Data** dialog box, click **Extract**.
3. Browse to a location on your local machine where you want to save the extracted data, and then click **Save**.
4. Publish the workbook's data source to Tableau Cloud: in Tableau Desktop, click **Server > Publish Data Source >** `<data-source-name>`.
5. If the **Tableau Server Sign In** dialog box displays, click the **Tableau Cloud** link, and follow the on-screen directions to sign in to Tableau Cloud.
6. In the **Publish Data Source to Tableau Cloud** dialog box, next to **Refresh Not Enabled**, click the **Edit** link.
7. In the flyout box that displays, for **Authentication**, change **Refresh not enabled** to **Allow refresh access**.
8. Click anywhere outside of this flyout to hide it.
9. Select **Update workbook to use the published data source**.
10. Click **Publish**. The data source displays in Tableau Cloud.
11. In Tableau Cloud, in the **Publishing Complete** dialog box, click **Schedule**, and follow the on-screen directions.
12. Publish the workbook to Tableau Cloud: in Tableau Desktop, with the workbook you want to publish displayed, click **Server > Publish Workbook**.
13. In the **Publish Workbook to Tableau Cloud** dialog box, click **Publish**. The workbook displays in Tableau Cloud.

Tableau Cloud checks for changes to the data source according to the schedule you set, and updates the published workbook if changes are detected.

For more information, see the following on the Tableau website:

- [Publish a Data Source](https://help.tableau.com/current/pro/desktop/en-us/publish_datasources.htm)
- [Comprehensive Steps to Publish a Workbook](https://help.tableau.com/current/pro/desktop/en-us/publish_workbooks_howto.htm)
- [Schedule Extract Refreshes as You Publish a Workbook](https://help.tableau.com/current/pro/desktop/en-us/publish_workbooks_schedules.htm)
