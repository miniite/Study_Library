---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/usage/01_Prerequisites_Use_your_Azure_Datab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Databricks data on Microsoft Power Platform - Prerequisites + Use your Azure Databricks data to build Power canvas apps

[← overview](<_index.md>) · [Use your Azure Databricks data to build Power Automate flows →](<02_Use_your_Azure_Databricks_data_to.md>) · section 1/5 of [Use Azure Databricks data on Microsoft Power Platform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to build apps in Power Apps and flows in Power Automate using Databricks data on Microsoft Power Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Before you connect to Azure Databricks from Power Platform, you must create a connection to Azure Databricks on Microsoft Power Platform.

To add your Azure Databricks data to your application, do the following:

1. From the leftmost navigation bar in Power Apps, click **Create**.
2. Click **Start with a blank canvas** and choose your desired canvas size to create a new canvas app.
3. From your application, click **Add data > Connectors > Azure Databricks**. Click the Azure Databricks connection you created.
4. Select a catalog from the **Choose a dataset** sidebar.
5. From the **Choose a dataset** sidebar, select all the tables you want to connect your canvas app to.
6. Click **Connect**.

**Data operations in Power Apps:**

The connector supports create, update, and delete operations, but only for tables that have a primary key defined. When performing create operations you must always specify the primary key.

Azure Databricks supports [generated identity columns](<../../21_Tables/generated_columns/_index.md>). In this case, primary key values are automatically generated on the server during row creation and cannot be manually specified.
