---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_dabs/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your bundle to use Autoscaling resources - Prerequisites

[← When this applies](<01_When_this_applies.md>) · [Step 1: Starting state (Provisioned) →](<03_Step_1_Starting_state_Provisioned.md>) · section 2/6 of [Update your bundle to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Update an existing Databricks Asset Bundle from Lakebase Provisioned to Lakebase Autoscaling resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin, you must have:

- Azure Databricks CLI version 1.2.0 or higher, which updates your existing resources in place. To check your version, run `databricks -v`.
- Authentication configured for your Azure Databricks workspace. See [Configure access to your workspace](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/tutorial#auth).
- CAN MANAGE permission on the Lakebase project. See [Manage project permissions](<../manage_project_permissions/_index.md>).
- An existing Lakebase database currently managed by a bundle as `database_instances`. If your setup includes a child instance, catalogs, or synced tables, this guide covers those too.

This page covers `database_instances`, `database_catalogs`, `synced_database_tables` (synced tables), and Databricks Apps.

## Resource mapping

| Provisioned | Autoscaling |
| --- | --- |
| Parent `database_instances` | `postgres_projects` plus an implicitly created `production` branch |
| Child `database_instances` | `postgres_branches` whose `branch_id` equals the child instance's `name` |
| Child instance's read-write endpoint | `postgres_endpoints` with `endpoint_id = "primary"` on the child branch |
| `database_catalogs` | `postgres_catalogs` whose `catalog_id` equals the catalog's `name` |
| `synced_database_tables` | `postgres_synced_tables` whose `synced_table_id` equals the synced table's `name` |

The project ID is the **parent** instance's `name`, lowercased. If you're unsure (for example, the name had uppercase letters), find your project in the Lakebase app's projects list and read its `project_id`.
