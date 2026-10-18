---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/external_apps_connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect external app to Lakebase using SDK

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect external applications to Lakebase using the Databricks SDK with OAuth token rotation (Python, Java, Go)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This guide shows how to connect external applications to Lakebase using standard Postgres drivers (psycopg, pgx, JDBC) with OAuth token rotation. You use the Azure Databricks SDK with a service principal and a connection pool that calls `generate_database_credential()` when opening each new connection, so you get a new token (60-minute lifetime) each time you connect. Examples are provided for Python, Java, and Go. For easier setup with automatic credential management, consider [Azure Databricks Apps](<../tutorial_databricks_apps_autoscaling/_index.md>) instead.

**What you'll build:** A connection pattern that uses OAuth token rotation to connect to Lakebase from an external application, then verify the connection works.

You need the Databricks SDK (Python v0.89.0+, Java v0.73.0+, or Go v0.109.0+). Complete the following steps in order:

Tip

For languages without Databricks SDK support (Node.js, Ruby, PHP, Elixir, Rust, etc.), see [Connect external app to Lakebase using API](<../external_apps_manual_api/_index.md>).

## Sections (read in order)

1. [How it works](<01_How_it_works.md>)
2. [2. Create Postgres role for the service principal](<02_2_Create_Postgres_role_for_the_ser.md>)
3. [5. Add connection code](<03_5_Add_connection_code.md>)
4. [6. Run and verify the connection](<04_6_Run_and_verify_the_connection.md>)
