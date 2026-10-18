---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/external_apps_manual_api/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect external app to Lakebase using API - Prerequisites

[← overview](<_index.md>) · [Add connection code →](<02_Add_connection_code.md>) · section 1/3 of [Connect external app to Lakebase using API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Connect external applications to Lakebase using REST API without SDK for languages like Node.js, Ruby, PHP
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-manual-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You need the same setup as the SDK approach: service principal, Postgres role, and connection details.

| Prerequisite | Key detail | More information |
| --- | --- | --- |
| **Service principal** | OAuth secret with **730-day** max lifetime; enable **Workspace access**. Note the **client ID** (UUID) for the Postgres role and env vars. | [Create service principal](<../external_apps_connect/_index.md>) |
| **Postgres role** | Create OAuth role in Lakebase SQL Editor: `databricks_create_role('{client-id}', 'SERVICE_PRINCIPAL')` and grant CONNECT, USAGE, SELECT/INSERT/UPDATE/DELETE. Use the client ID from step 1. | [Create Postgres role](<../external_apps_connect/_index.md>) |
| **Connection details** | From Lakebase Console **Connect**: **endpoint name** (`projects/.../branches/.../endpoints/...`), **host**, **database** (usually `databricks_postgres`). | [Get connection details](<../external_apps_connect/_index.md>) |

## How it works

The manual API approach requires two token exchanges:



**Token lifetimes:**

- **Service Principal secret:** Up to 730 days (set during creation)
- **Workspace OAuth token:** 60 minutes (step 1)
- **Database credential:** 60 minutes (step 2)

**Token scoping:** Database credentials are workspace-scoped. While the `endpoint` parameter is required, the returned token can access any database or project in the workspace that the service principal has permissions for.

## Set environment variables

Set these environment variables before running your application:

```bash
# Databricks workspace authentication
export DATABRICKS_HOST="https://your-workspace.databricks.com"
export DATABRICKS_CLIENT_ID="<service-principal-client-id>"
export DATABRICKS_CLIENT_SECRET="<your-oauth-secret>"

# Lakebase connection details (from prerequisites)
export ENDPOINT_NAME="projects/<project-id>/branches/<branch-id>/endpoints/<endpoint-id>"
export PGHOST="<endpoint-id>.database.<region>.cloud.databricks.com"
export PGDATABASE="databricks_postgres"
export PGUSER="<service-principal-client-id>"   # Same UUID as client ID
export PGPORT="5432"
```
