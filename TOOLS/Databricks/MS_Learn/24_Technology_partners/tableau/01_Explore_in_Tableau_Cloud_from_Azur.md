---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/tableau/01_Explore_in_Tableau_Cloud_from_Azur"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Tableau and Azure Databricks - Explore in Tableau Cloud from Azure Databricks

[← overview](<_index.md>) · [General requirements to connect Tableau and Azure Databricks →](<02_General_requirements_to_connect_Ta.md>) · section 1/6 of [Connect Tableau and Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use Partner Connect to connect from Azure Databricks to Tableau Desktop and how to connect from Tableau Desktop or Tableau Cloud to Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When using Azure Databricks as a data source with Tableau Cloud, you can create Tableau datasources from tables or schemas directly from the Databricks UI.

### Requirements

- Your data must be in Unity Catalog, and your compute (cluster) must be Unity Catalog enabled. Hive metastore is not currently supported.

### Explore Azure Databricks tables in Tableau Cloud

1. Sign in to your Databricks workspace and click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar to open Catalog Explorer.
2. Select a compute resource from the catalog panel in the top left.
3. Open a catalog and select the schema or table that you want to explore. Do not select from a hive metastore or the samples catalog.
4. On the upper right, click **Use with BI tools** for a schema or **Open in a dashboard** for a table.
5. Select **Explore in Tableau Cloud** from the dropdown menu.
6. Verify that the selected **Compute** and schema or table are correct, and then click **Explore in Tableau Cloud**.
7. A new tab will open and prompt you to sign in to your Tableau Cloud account.
8. After signing in to Tableau, you will be prompted to sign back in to Azure Databricks.
9. After logging in to Azure Databricks, you can start building a Tableau dashboard in the workbook editor.

### Features and notes

- You can explore either a table or a schema. When exploring a schema, you must select a table from the Tableau **Data Source** panel before you can start building a dashboard.
- Databricks enforces **OAuth** as the auth mode when publishing to Tableau Cloud.
- The published datasource is in draft mode and not saved anywhere. You must save it within Tableau Cloud to make it accessible to others.
