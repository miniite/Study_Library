---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage your Lakebase Postgres projects, branches, computes, roles, databases, catalogs, and synced tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Manage all aspects of your Lakebase Postgres projects. You can create, configure, and maintain projects, branches, computes, roles, and databases.

## Management topics

| Topic | Description |
| --- | --- |
| [Manage projects](<manage_projects.md>) | Create, configure, and manage Lakebase Postgres projects. Control project settings, resources, and lifecycle. |
| [Manage project permissions](<manage_project_permissions/_index.md>) | Grant project permissions to control who can manage infrastructure. |
| [Manage branches](<manage_branches/_index.md>) | Create and manage branches for development, testing, and production environments. |
| [Manage computes](<manage_computes/_index.md>) | Configure and manage compute resources for your projects, including sizing and scaling options. |
| [Manage roles](<manage_roles/_index.md>) | Create, manage, and configure database roles and permissions for secure access control. |
| [Manage databases](<manage_databases.md>) | Create and manage databases within your projects for different applications and workloads. |
| [Manage updates](<updates.md>) | Manage compute and Postgres version updates for your projects. |

## Backup and restore

| Topic | Description |
| --- | --- |
| [Backup and restore methods](<backup_methods.md>) | Overview of backup and restore options for Lakebase Postgres. |
| [Point-in-time restore](<point_in_time_restore.md>) | Create a branch from any point in time within your restore window. |
| [Snapshots](<snapshots/_index.md>) | Create and manage manual snapshots of your database. |
| [Postgres pg\_dump & pg\_restore](<pg_dump_restore.md>) | Export and import databases using standard Postgres pg\_dump and pg\_restore tools. |

## Monitor

| Topic | Description |
| --- | --- |
| [Metrics dashboard](<metrics/_index.md>) | View CPU, memory, connection, and database metrics in the Lakebase dashboard. |
| [Monitor active queries](<active_queries.md>) | View and manage currently running queries on your database. |
| [Monitor query performance](<query_performance.md>) | Analyze slow queries and optimize database performance. |
| [System operations](<operations.md>) | Monitor system operations and database activity. |

## Data protection

| Topic | Description |
| --- | --- |
| [Data protection](<data_protection.md>) | Overview of data protection features for Lakebase Postgres. |
| [Protected branches](<protected_branches.md>) | Prevent accidental deletion or modification of production branches. |
| [Customer-managed keys for Lakebase](<customer_managed_keys.md>) | Encrypt your data using your own encryption keys. |
| [Private Link for Lakebase](<private_link.md>) | Connect to Lakebase over a private network without traversing the public internet. |

## Management tools

| Tool | Description |
| --- | --- |
| [Get started with the Databricks CLI for Lakebase](<cli/_index.md>) | Manage projects, branches, and computes from the command line or in scripts and CI/CD pipelines. |
| [Lakebase API guide](<api_usage/_index.md>) | Use the REST API and SDKs to manage infrastructure programmatically. |
| [Get started with Terraform for Lakebase](<automate_with_terraform/_index.md>) | Use Terraform to create and manage Lakebase projects, branches, and endpoints as code. |

## Limits

See [Project limits](<manage_projects.md#limits>) for maximum projects, branches, history retention, and other resource limits.
