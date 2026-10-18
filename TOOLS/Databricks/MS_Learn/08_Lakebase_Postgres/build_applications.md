---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/build_applications"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/build-applications"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build applications

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/build-applications)

<!-- explainer:start -->
> **From Microsoft Learn** - Build applications backed by Lakebase Postgres. Databricks Apps with managed connections, or external apps using SDK, API, or Data API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/build-applications](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/build-applications); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase gives your application a serverless Postgres database with native Databricks integration. Use [Databricks Apps](<databricks_apps.md>) (recommended) for managed identity, automatic credentials, and built-in deployment. Use external applications when you must run in existing infrastructure or with a specific runtime outside Databricks.

## Pick where your app runs

| Approach | Description |
| --- | --- |
| [Databricks Apps](<databricks_apps.md>) | **Recommended.** The platform manages credentials and deployment. Best for new apps, dashboards, and internal tools. |
| [Manual OAuth tutorial](<tutorial_databricks_apps_autoscaling/_index.md>) | Use when you need explicit control over OAuth token rotation, or your app code already manages its own connection lifecycle. |
| [External apps with SDK](<external_apps_connect/_index.md>) | Use when your app runs outside Databricks in Python, Java, or Go. SDK handles workspace token rotation. |
| [External apps with API](<external_apps_manual_api/_index.md>) | Use when your app runs outside Databricks in Node.js, Ruby, PHP, or any other language. You manage token rotation yourself. |

## Databricks Apps vs external applications

| **Aspect** | **Databricks Apps** | **External applications** |
| --- | --- | --- |
| **Deployment** | Runs on Databricks platform | Runs on external infrastructure |
| **Identity** | Platform provides app service principal automatically | Create and manage service principal manually |
| **Setup** | Create Postgres role; configure connection in app.yaml | Create service principal, Postgres role, and configure connection parameters |
| **Authentication** | WorkspaceClient uses app identity automatically (no credentials in code) | WorkspaceClient requires explicit service principal credentials |
| **Best for** | New apps, rapid prototyping, internal tools | Existing infrastructure, specific frameworks, systems outside Databricks |

## Lightweight data access

If your application doesn't need a full server, the [Data API](<data_api/_index.md>) exposes your Postgres tables as REST endpoints. This works for serverless functions, mobile apps, or environments without a Postgres driver.
