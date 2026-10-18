---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/tutorial_databricks_apps_autoscaling/02_Step_1_Create_your_app_and_databas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect a custom Databricks app to Lakebase - Step 1: Create your app and database

[← How it works](<01_How_it_works.md>) · [Step 2: Configure database authentication and schema →](<03_Step_2_Configure_database_authenti.md>) · section 2/4 of [Connect a custom Databricks app to Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to connect a Databricks app to Lakebase using service principal authentication with automatic OAuth token rotation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

First, create both a Databricks app and a Lakebase project. The app automatically gets a service principal identity that you'll use for database authentication.

### Create the app

Create a new Databricks app using the **Flask Hello world** template. See [Create a Databricks app from a template](<../../19_Apps/create_app_template.md>).

After you create the app, go to the app's **Environment** tab and note the `DATABRICKS_CLIENT_ID` value (UUID format like `6b215d2b-f099-4bdb-900a-60837201ecec`). This becomes your app's Postgres username for OAuth authentication.

Note

Don't deploy the app yet. Configure the database connection first.

### Create the database

Create a new Lakebase project to host your database. Click the ![App icon.](<../../_media/appicon_0c97af_b070cd.svg>) app switcher, select **Lakebase Postgres**, then create a new project with a name (for example, `my-app-db`) and Postgres version (accept the default Postgres 17). For complete setup details, see [Create a project](<../manage_projects.md#create-projects>).

Wait for the compute to become active (approximately 1 minute) before proceeding.
