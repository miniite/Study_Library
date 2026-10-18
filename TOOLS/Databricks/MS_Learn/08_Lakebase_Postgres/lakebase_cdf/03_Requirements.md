---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_cdf/03_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Change Data Feed - Requirements

[← Use cases](<02_Use_cases.md>) · [Set up Lakebase CDF →](<04_Set_up_Lakebase_CDF.md>) · section 3/9 of [Lakebase Change Data Feed](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Store row-level changes from your Lakebase Postgres tables as Unity Catalog managed Delta tables with Lakebase Change Data Feed (CDF)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Lakebase:** A [Lakebase project](<../manage_projects.md#create-projects>) running Postgres 16, 17, or 18.
- **Source database:** Source tables can reside in any single database in your Lakebase project. CDF captures changes from one database per feed; it is not limited to the `databricks_postgres` database that each project is created with.
- **Unity Catalog:** The identity configuring CDF needs **USE CATALOG**, **USE SCHEMA**, and **CREATE TABLE** on the destination catalog and schema. See [Grant permissions on an object](<../../27_Unity_Catalog/manage_privileges/_index.md>).
- **Default storage:** Destination catalogs configured with default storage are not supported.
- **Lakebase project:** Your Postgres role requires **CAN MANAGE** permissions on the Lakebase project. Project owners have **CAN MANAGE** by default. See [Manage project permissions](<../manage_project_permissions/_index.md>).
- **Data types:** See [Data type mapping](#data-type-mapping). Types without a direct Delta equivalent are stored as STRING.

Note

**Free Edition:** [Databricks Free Edition](<../../03_Sign_up_for_Databricks/free_edition.md>) workspaces use [default storage](<../../25_Administration/default_storage.md>) for the catalog created with the workspace. To use Lakebase CDF, [create a catalog](<../../06_Data_guides/create_catalog/_index.md>) whose managed **Storage location** is an external location.
