---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get a Postgres database

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/get-started)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a Lakebase project, connect with psql or any Postgres client, and create your first table with sample data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/get-started](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By the end of this guide, you'll have a running Postgres database with sample data, ready to connect to your application or integrate with the Databricks lakehouse.

**Steps:** ① [Create a project](#step-1-create-your-first-project) → ② [Connect](#step-2-connect-to-your-database) → ③ [Create a table](#step-3-create-your-first-table)

## Step 1: Create your first project

Open the Lakebase Postgres app from the app switcher.

![App switcher](<../_media/lakebase_apps_switcher_0aba9a_8ef10e.png>)

Select **Autoscaling** to access the Lakebase UI.

Click **New project**. Give your project a name and select your Postgres version. Your project is created with a single `production` branch, a default `databricks_postgres` database, and compute resources configured for the branch.

![Create project dialog](<../_media/create_project_dialog_a4b166_cef6e9.png>)

It may take a few moments for your compute to activate. The compute for the `production` branch has scale-to-zero enabled by default with a 24-hour inactivity timeout, but you can configure this setting if needed.

The region for your project is automatically set to your workspace region. See [Region availability](<manage_projects.md#availability>).

Learn more: [Create a project](<manage_projects.md#create-projects>) | [Autoscaling](<autoscaling.md>) | [Scale to zero](<scale_to_zero.md>)

## Step 2: Connect to your database

From your project, select the **production** branch and click **Connect**. Connection strings work with any standard Postgres client (`psql`, pgAdmin, DBeaver, or application frameworks).

![Connect dialog](<../_media/connect_oauth_efb00d_653e55.png>)

To connect with your Azure Databricks identity, copy the `psql` snippet from the connection dialog, run it in your terminal, and paste the OAuth token when prompted:

```bash
psql 'postgresql://your-email@databricks.com@ep-abc-123.databricks.com/databricks_postgres?sslmode=require'
```

Learn more: [Connection quickstart](<connect_overview.md>) | [psql](<connect_psql.md>) | [pgAdmin](<connect_pgadmin.md>) | [Postgres clients](<postgres_clients.md>)

## Step 3: Create your first table

The Lakebase SQL Editor comes preloaded with sample SQL. From your project, select the **production** branch, open the SQL Editor, and run the provided statements to create a `playing_with_lakebase` table and insert sample data.

![SQL Editor with preloaded sample SQL](<../_media/lakebase_sql_create_table_a0b750_57bba6.png>)

Learn more: [SQL Editor](<sql_editor.md>) | [Tables Editor](<table_editor.md>) | [Postgres clients](<postgres_clients.md>)

## Next steps

| Next step | Description |
| --- | --- |
| [Serve lakehouse data](<quickstart_synced_tables.md>) | Sync Unity Catalog tables into Postgres for low-latency app reads. |

## Additional resources

| Resource | Description |
| --- | --- |
| [Build an app](<databricks_apps.md>) | Deploy a Databricks App with automatic Lakebase connection. |
| [Register in Unity Catalog](<register_uc/_index.md>) | Unified governance, lineage, and cross-source queries. |
| [Core concepts](<core_concepts.md>) | Autoscaling, scale-to-zero, branching, and how they work. |
| [Projects](<projects_f51e42.md>) | Architecture, branching model, and product overview. |
