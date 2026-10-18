---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_terraform/08_What_s_possible_now_that_you_ve_up"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your Terraform configuration to use Autoscaling resources - What's possible now that you've upgraded

[← Postgres roles and databases](<07_Postgres_roles_and_databases.md>) · [overview ↑](<_index.md>) · section 8/8 of [Update your Terraform configuration to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Update an existing Terraform configuration from Lakebase Provisioned to Lakebase Autoscaling using import blocks. Covers database instances, catalogs, and synced tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Once your project is managed as Autoscaling, you can do things that weren't available on Provisioned. Some highlights:

- **[Branching](<../branches/_index.md>)**. Create instant, isolated copies of your database for development, testing, or recovery. Includes [protected branches](<../protected_branches.md>) and [point-in-time branching](<../point_in_time_branching.md>).
- **[Scale to zero](<../scale_to_zero.md>)**. Pause compute on inactive branches to save cost.
- **[Instant restore](<../point_in_time_restore.md>)**. Recover to any moment within your retention window (up to 30 days).
- **[Read replicas](<../read_replicas.md>)**. Separate read-only compute endpoints sharing the same storage.
- **[Snapshots](<../snapshots/_index.md>)**. Point-in-time captures of your root branch, manual or scheduled.

For a complete production-ready Terraform configuration that uses many of these together, see [Typical Lakebase project setup with Terraform](<../terraform_typical_project.md>).

## Additional resources

- [Autoscaling by default](<../upgrade_to_autoscaling/_index.md>)
- [Get started with Terraform for Lakebase](<../automate_with_terraform/_index.md>)
- [`databricks_postgres_project` on the Terraform Registry](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/postgres_project)
