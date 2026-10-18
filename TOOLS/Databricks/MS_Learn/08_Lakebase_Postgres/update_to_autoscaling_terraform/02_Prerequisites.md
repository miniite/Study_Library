---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_terraform/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your Terraform configuration to use Autoscaling resources - Prerequisites

[← When this applies](<01_When_this_applies.md>) · [Resource mapping →](<03_Resource_mapping.md>) · section 2/8 of [Update your Terraform configuration to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Update an existing Terraform configuration from Lakebase Provisioned to Lakebase Autoscaling using import blocks. Covers database instances, catalogs, and synced tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The current implementation of the Autoscaling Terraform provider does not detect changes made outside Terraform. If a resource is modified manually outside of Terraform, the next `terraform apply` will not surface those differences. It only applies updates based on the Terraform configuration. For more details, see the [`databricks_postgres_project` reference](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/postgres_project).

Before you begin, you need:

- Terraform 1.7 or higher. The `import` block and the `removed` block together require Terraform 1.7+.
- A service principal configured for OAuth machine-to-machine (M2M) authentication with CAN MANAGE permission on the project. See [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>) and [Manage project permissions](<../manage_project_permissions/_index.md>).
- An existing Lakebase database currently managed by Terraform as `databricks_database_instance`. If your setup includes a child instance, a `databricks_database_database_catalog`, or a `databricks_database_synced_database_table`, this guide covers those too. See "Confirm your instance is on Autoscaling" section below to find out whether your Database Instance has been successfully migrated or not yet.
- If you have a synced table to update to Autoscaling Terraform, this guide assumes that the source Delta table already exist in Unity Catalog with an `id INTEGER NOT NULL` column. This guide refers to it as `main.default.orders`; substitute your real source table's full name.

Switching an app from a `databricks_database_instance` to a `databricks_postgres_project` resource is not yet covered.

### Confirm your instance is on Autoscaling

Before updating your Terraform configuration, confirm the upgrade to Autoscaling has completed for your Database Instance. The `import` blocks in Step 2 adopt an Autoscaling project, branches, and endpoints that only exist after the upgrade finishes.

To check:

1. open the **Provisioned** page in the Lakebase app, find your instance, and click through to the instance page.
2. A banner on the instance page confirms whether the upgrade has completed successfully.
3. Click the "Go to autoscaling UI". When you're in the Autoscaling UI Project page, click "Settings". Find the Resource name, click on two squares near the Resource name input field to copy the Autoscaling Project Resource name. You will be using it to reference the resources in the Terraform import block.

If the upgrade hasn't finished yet, wait until it does before proceeding. To request an expedited upgrade, contact your account team or Databricks Support.
