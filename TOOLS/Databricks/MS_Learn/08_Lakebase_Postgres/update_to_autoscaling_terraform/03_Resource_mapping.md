---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_terraform/03_Resource_mapping"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your Terraform configuration to use Autoscaling resources - Resource mapping

[← Prerequisites](<02_Prerequisites.md>) · [Step 1: Starting state (Provisioned) →](<04_Step_1_Starting_state_Provisioned.md>) · section 3/8 of [Update your Terraform configuration to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Update an existing Terraform configuration from Lakebase Provisioned to Lakebase Autoscaling using import blocks. Covers database instances, catalogs, and synced tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Provisioned | Autoscaling |
| --- | --- |
| Parent `databricks_database_instance` | `databricks_postgres_project` plus an implicitly created `production` branch |
| Parent instance's read-write endpoint | `databricks_postgres_endpoint` with `endpoint_id = "primary"` on the `production` branch |
| Parent instance HA (`node_count`, readable secondaries) | a compute `group` on the `production` endpoint's `spec` |
| Child `databricks_database_instance` (optional) | `databricks_postgres_branch` whose `branch_id` equals the child instance's `name` |
| Child instance's read-write endpoint | `databricks_postgres_endpoint` with `endpoint_id = "primary"` on the child branch |
| `databricks_database_database_catalog` (optional) | `databricks_postgres_catalog` with the same `catalog_id` |
| `databricks_database_synced_database_table` (optional) | `databricks_postgres_synced_table` with the same `synced_table_id` |

Every Provisioned instance maps to a branch named `production` on its Autoscaling project. A child instance is the exception: it maps to a separate branch whose `branch_id` equals the child instance's `name`.

The project ID is your **parent** instance's `name`, lowercased — if the name has uppercase letters, the project ID is the lowercased form. Confirm it in the Databricks UI before importing. All branch import IDs use that project ID as the project segment, even for the child branch.
