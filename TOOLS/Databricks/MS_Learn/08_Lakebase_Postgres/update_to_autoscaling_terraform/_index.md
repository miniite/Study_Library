---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_terraform"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your Terraform configuration to use Autoscaling resources

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform)

<!-- explainer:start -->
> **From Microsoft Learn** - Update an existing Terraform configuration from Lakebase Provisioned to Lakebase Autoscaling using import blocks. Covers database instances, catalogs, and synced tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This guide walks you through updating an existing Terraform configuration to use Lakebase Autoscaling resources (`databricks_postgres_project`, `databricks_postgres_branch`, `databricks_postgres_endpoint`, `databricks_postgres_catalog`, `databricks_postgres_synced_table`).

## Sections (read in order)

1. [When this applies](<01_When_this_applies.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Resource mapping](<03_Resource_mapping.md>)
4. [Step 1: Starting state (Provisioned)](<04_Step_1_Starting_state_Provisioned.md>)
5. [Step 2 (Apply 1): Adopt the Autoscaling resources](<05_Step_2_Apply_1_Adopt_the_Autoscali.md>)
6. [Step 3 (Apply 2): Remove the Provisioned resources from Terraform state](<06_Step_3_Apply_2_Remove_the_Provisio.md>)
7. [Postgres roles and databases](<07_Postgres_roles_and_databases.md>)
8. [What's possible now that you've upgraded](<08_What_s_possible_now_that_you_ve_up.md>)
