---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/tutorial_databricks_apps_autoscaling/01_How_it_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect a custom Databricks app to Lakebase - How it works

[← overview](<_index.md>) · [Step 1: Create your app and database →](<02_Step_1_Create_your_app_and_databas.md>) · section 1/4 of [Connect a custom Databricks app to Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to connect a Databricks app to Lakebase using service principal authentication with automatic OAuth token rotation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/tutorial-databricks-apps-autoscaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps authenticate to Lakebase using OAuth tokens that expire after one hour. To handle this, you create a Postgres role for your app's [service principal](<../../25_Administration/service_principals.md>), then configure your app to automatically generate fresh tokens whenever it needs to connect to the database. The app uses a connection pool. The pool creates new connections with fresh tokens as needed, so your app never uses expired credentials.

When you deploy the app to Azure Databricks, it runs as its service principal and generates tokens for that identity. When you test locally, the app runs as your Azure Databricks user account and generates tokens for you. Both use the same token rotation code. Only the authentication context changes.

## Prerequisites

To complete this tutorial, you need:

- Access to an Azure Databricks workspace with Lakebase Postgres Autoscaling enabled. Contact your workspace admin if you don't see Lakebase in the app switcher.
- [Permission to create apps](<../../19_Apps/permissions.md>)
- Basic familiarity with Python and SQL
- [Databricks CLI installed](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) for local development
- Python 3.9 or later installed locally
