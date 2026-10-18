---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/tutorial_databricks_apps_autoscaling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect a custom Databricks app to Lakebase

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect a Databricks app to Lakebase using service principal authentication with automatic OAuth token rotation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial shows you how to connect a Databricks app to Lakebase with automatic credential rotation. The app generates fresh database credentials from Databricks before they expire. The example uses **Flask**, but the authentication pattern applies to any framework.

## Sections (read in order)

1. [How it works](<01_How_it_works.md>)
2. [Step 1: Create your app and database](<02_Step_1_Create_your_app_and_databas.md>)
3. [Step 2: Configure database authentication and schema](<03_Step_2_Configure_database_authenti.md>)
4. [Step 3: Build and configure your application](<04_Step_3_Build_and_configure_your_ap.md>)
