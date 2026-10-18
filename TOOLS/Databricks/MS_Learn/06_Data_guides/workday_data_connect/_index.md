---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/workday_data_connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workday Data Connect catalog federation

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use catalog federation to govern Workday Data Connect Iceberg tables in Unity Catalog and query them directly from Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect](https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Workday Data Connect Connector** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Use Workday Data Connect catalog federation to read Workday Data Connect tables directly from cloud storage and add them to Unity Catalog as foreign tables. Queries run entirely on Azure Databricks compute, so data teams can discover, govern, and query these tables from Azure Databricks without building ETL pipelines. Data access is read-only.

Azure Databricks authenticates to the Workday Data Connect catalog as a Workday Integration System User (ISU) that you register as a principal, using OAuth with a private key.

Workday calls this product Workday Data Lake. Partner documentation, including this page, calls it Workday Data Connect.

To learn more about catalog federation, see [What is catalog federation?](<../catalog_federation.md>).

Note

This connector doesn't ingest or copy data into Azure Databricks, and it isn't related to the Lakeflow Connect ingestion connectors for Workday. To ingest Workday data into Azure Databricks instead, see [Workday Reports connector](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/workday-reports) or [Workday HCM connector](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/workday-hcm-overview).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Create a connection](<02_Step_1_Create_a_connection.md>)
3. [Step 2: Create a foreign catalog](<03_Step_2_Create_a_foreign_catalog.md>)
4. [Step 3: Grant permissions and query the catalog](<04_Step_3_Grant_permissions_and_query.md>)
