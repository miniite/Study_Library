---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_terraform/01_When_this_applies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your Terraform configuration to use Autoscaling resources - When this applies

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/8 of [Update your Terraform configuration to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Update an existing Terraform configuration from Lakebase Provisioned to Lakebase Autoscaling using import blocks. Covers database instances, catalogs, and synced tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before following this guide, confirm your Lakebase instance has been upgraded to Autoscaling. Since March 12, 2026, new Lakebase instances created through the Database instance API are created as Autoscaling projects — your Terraform configuration is the only part that still references them using `databricks_database_instance`.
Existing Provisioned instances are also being automatically upgraded to Autoscaling starting June 2026.
In both cases, the Terraform configuration update steps are the same.
See "Confirm your instance is on Autoscaling" section below to find out whether your Database Instance has been successfully migrated or not yet.

## How the update works

The update is in-place. Your data is not moved or copied. Terraform stops tracking the Provisioned resources and starts managing the same underlying database through the Autoscaling resources, unlocking capabilities like scale-to-zero and branching.

The change takes exactly two `terraform apply` calls: one to adopt the Autoscaling resources, and one to remove the Provisioned ones from Terraform state.

For the conceptual differences between Provisioned and Autoscaling, see [Autoscaling by default](<../upgrade_to_autoscaling/_index.md>). This page covers only the Terraform configuration update.
