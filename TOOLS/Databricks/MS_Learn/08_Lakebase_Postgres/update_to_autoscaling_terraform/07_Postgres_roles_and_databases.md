---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_terraform/07_Postgres_roles_and_databases"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your Terraform configuration to use Autoscaling resources - Postgres roles and databases

[← Step 3 (Apply 2): Remove the Provisioned resources from Terraform state](<06_Step_3_Apply_2_Remove_the_Provisio.md>) · [What's possible now that you've upgraded →](<08_What_s_possible_now_that_you_ve_up.md>) · section 7/8 of [Update your Terraform configuration to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Update an existing Terraform configuration from Lakebase Provisioned to Lakebase Autoscaling using import blocks. Covers database instances, catalogs, and synced tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Once the Autoscaling resources are in your configuration, you can use Terraform to create and update Postgres roles and databases going forward via `databricks_postgres_role` and `databricks_postgres_database`. Roles and databases that already exist in your database but are not declared in Terraform will not be removed — Terraform only destroys resources it tracks in state. Importing roles and databases that existed before the configuration update is not yet supported. See the [`databricks_postgres_role`](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/postgres_role) and [`databricks_postgres_database`](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/postgres_database) reference pages, or [Typical Lakebase project setup with Terraform](<../terraform_typical_project.md>) for a complete example.

Like the `production` branch and `primary` endpoint, every Autoscaling project also has an implicitly created role and database.
