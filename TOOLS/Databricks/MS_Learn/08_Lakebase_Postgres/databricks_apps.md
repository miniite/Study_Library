---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/databricks_apps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/databricks-apps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Using Lakebase with Databricks Apps

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/databricks-apps)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect a Lakebase database to a Databricks app using a template to store transactional data in managed Postgres
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/databricks-apps](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/databricks-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps lets you build and deploy interactive applications directly in your Azure Databricks workspace. Adding Lakebase as a resource gives your app a fully managed Postgres backend. Azure Databricks creates a service principal for your app, grants it a matching Postgres role, and injects connection details as environment variables. Your app connects to a fully managed Postgres database without managing credentials or connection strings.

![Architecture diagram showing client, Databricks Apps, and LKB integration](<../_media/lakebase_apps_architecture_e942f3_608161.png>)

This tutorial walks you through deploying a template app connected to a Lakebase database. By the end, you'll have a running app with data you can inspect and query directly from Lakebase, and optionally register in Unity Catalog alongside your lakehouse data.

## Prerequisites

Before you begin, make sure you have the following:

- Access to an Azure Databricks workspace with Lakebase and [serverless compute](<../18_Compute/serverless.md>) enabled. Contact your workspace admin if needed.
- Permission to create compute resources and apps.

## Step 1: Provision a Lakebase project

A Lakebase project is a managed Postgres instance that your app connects to as a resource. Projects are organized into [branches](<manage_branches/_index.md>), each representing an isolated database environment.

To create a Lakebase project, see [Get a Postgres database](<get_started.md>). Lakebase creates your project with a `production` branch and a `databricks_postgres` database.

## Step 2: Create a Databricks app

Azure Databricks provides three autoscaling app templates that demonstrate Lakebase integration using a todos app: Dash, Flask, and Streamlit. To create an app from a template:

1. In your Azure Databricks workspace, click the ![App icon.](<../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**.
2. Click **+ Create app**.
3. Select your preferred template from the **Database** tab.

![Flask + LKB app template](<../_media/lakebase_postgres_app_template_1d795b_14a432.png>)

## Step 3: Configure a database resource

Adding Lakebase as a resource creates a service principal with the correct database permissions and injects your connection details as [environment variables](<../19_Apps/lakebase.md#lakebase-variables>) into the app. This lets the template connect to your database automatically, without any connection strings in your code.

In the **Configure** step, configure the following settings.

1. For **App resources**, select your Lakebase project, branch, and database. Branch names appear as IDs. To match IDs to names, see your project's [branches page](<manage_branches/_index.md>).
2. For **Compute size**, select **Medium**. This controls [app server compute](<../19_Apps/compute_size.md>), which is separate from the Lakebase database compute and scales independently.

![Database resource configuration showing project, branch, and database selection](<../_media/app_database_resource_config_d7c4a0_1de2d2.png>)

For more information, see [Add a Lakebase resource to a Databricks app](<../19_Apps/lakebase.md>).

## Step 4: Review authorizations

Each Databricks app runs as its own [service principal](<../19_Apps/auth/_index.md>), a dedicated identity separate from any individual user. When you connect Lakebase as a resource, Azure Databricks creates a matching [Postgres role](<postgres_roles/_index.md>) for that service principal and grants it full database access. No manual role setup is required.

![Authorization review showing service principal permissions](<../_media/app_authorization_review_731979_6cacc2.png>)

## Step 5: Name your app and install

Lakebase uses the app name to generate a schema name in the format `{app-name}_schema_{service-principal-id}` (hyphens removed from the ID). You can't change the app name after creation, but you can rename the schema later. The template defaults to `lakebase-autoscaling-app`.

Click **Create app** to create the app.

## Step 6: Deploy the app

After you create the app, compute starts automatically and your app deploys in about 2-3 minutes without any further action. When the app status shows **Running**, click the URL next to it to open your app.

![App overview showing Running status and active compute](<../_media/app_running_status_3ee6f3_14029d.png>)

## Step 7: Verify the integration

Add a few todos in your app. In your Lakebase project, open **Tables** and select the todos table under your app's schema. The app's service principal wrote those rows using the connection details injected in Step 3.

![LKB Tables view showing todos written by the app](<../_media/lakebase_tables_todos_f875ae_2f6dbd.png>)

To query the data directly, use the SQL Editor in your Lakebase project. Because Lakebase scales to zero when idle, the first query after a long pause might take a few seconds to respond. For other connection options, see [Connect to your database](<connect.md>).

## Step 8: Query through Unity Catalog (optional)

By default, your app's Lakebase data is accessible directly through Postgres connections. Registering it in Unity Catalog makes it queryable alongside your lakehouse data using standard Databricks SQL. You can then join your app's transactional tables with Delta tables in the same query.

To register, open Catalog Explorer and create a new catalog. Select **Lakebase Postgres** as the catalog type, choose **Autoscaling**, and select the same project and branch as your app. See [Register a Lakebase database in Unity Catalog](<register_uc/_index.md>) for full details.

Note that schema names in Unity Catalog preserve hyphens from your app name. Both the catalog and schema names require backtick quoting:

```sql
SELECT * FROM `your-catalog-name`.`lakebase-autoscaling-app_schema_aeb6ff9198ff4752af7dfc6d4cf570d0`.todos;
```

## Additional resources

- [Get started with Databricks Apps](<../19_Apps/get_started.md>)
- [Develop Databricks apps](<../19_Apps/app_development.md>)
- [Connect to your database](<connect.md>)
