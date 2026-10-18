---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/upgrade_to_autoscaling/02_Upgrade_of_existing_Provisioned_in"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/upgrade-to-autoscaling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade to Autoscaling - Upgrade of existing Provisioned instances to Autoscaling

[← New instances are created as Autoscaling projects](<01_New_instances_are_created_as_Autos.md>) · [overview ↑](<_index.md>) · section 2/2 of [Upgrade to Autoscaling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how new Lakebase instances are created as Autoscaling projects and how existing Provisioned instances are upgraded to the Autoscaling platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/upgrade-to-autoscaling](https://learn.microsoft.com/en-us/azure/databricks/oltp/upgrade-to-autoscaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks has upgraded all Lakebase Provisioned instances to the Lakebase Autoscaling platform. The upgrade completed in July 2026.

The upgrade is automatic. Connections restart briefly during the transition. **Your existing connection strings, API calls, Declarative Automation Bundles, and Terraform configurations continue to work without modification.**

Note

The upgrade changes only the compute platform, not your data. All database objects are preserved: schemas, tables, indexes, primary keys, foreign keys, Postgres roles, and grants. DLT pipeline IDs are also preserved.

After the upgrade, the following changes apply:

- **Compute sizing.** Your instance's Provisioned capacity maps to an Autoscaling min/max CU range. See [Compute size](#compute) for the mapping table. You can change min/max CU after the upgrade using the Lakebase Autoscaling UI or the [Postgres API](https://docs.databricks.com/api/postgres/v1/postgres).
- **Both UIs available.** Your instances can be managed through both the new Autoscaling UI and the familiar Provisioned UI, which remains available until **September 1, 2026**.
- **Project name and display name.** The upgrade preserves your project ID and UID. The display name (`display_name`) receives an `(upgraded)` suffix, so an instance named `my-instance` appears as `my-instance (upgraded)` in the Autoscaling UI and the [Postgres API](https://docs.databricks.com/api/postgres/v1/postgres). The upgraded instance appears in both the [Database instance API](https://docs.databricks.com/api/database/v1/database-instance) and the Postgres API, with the same UID in each.
- **New regional connection string.** Each instance receives a new regional connection string that has optimized ingress. Your existing global connection string is available in the Provisioned UI; your new regional connection string is available in the Autoscaling UI.

  - **Existing connection strings.** Provisioned connection strings (without a region) continue to work over existing Inbound Private Link and do not require Service Direct Private Link.
  - **New regional connection string.** If you use Private Link and connect to Lakebase from outside the Azure Databricks workspace, you must configure [inbound Private Link for performance-intensive services](<../../26_Security_compliance/service_direct_privatelink/_index.md>) to use the new regional connection string.
- **DABs and Terraform.** To use new autoscaling features such as scale-to-zero, update your bundles to use `postgres_projects` (see [bundle resources](<../../23_Developers/resources/_index.md>)) or your Terraform to use the [databricks\_postgres\_project](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/postgres_project) resource. For step-by-step Terraform instructions, see [Update your Terraform configuration to use Autoscaling resources](<../update_to_autoscaling_terraform/_index.md>).
- **Forward ETL (private preview).** The Forward ETL private preview feature on Lakebase Provisioned is no longer supported and will be unavailable in a future update. To continue syncing data to the Lakehouse after the upgrade, set up [Lakebase Change Data Feed](<../lakebase_cdf/_index.md>) on the Autoscaling platform.
- **REST API, PostgREST (private preview).** The REST API (PostgREST) private preview feature on Lakebase Provisioned continues to work after the upgrade but is no longer supported and will be unavailable in a future update. Its replacement, the [Data API](<../data_api/_index.md>), is available on the Autoscaling platform.
- **High availability.** If high availability was enabled on your Provisioned instance, it is retained after the upgrade.
- **Autoscaling enhancements.** Your instances support autoscaling features. Lakebase Autoscaling adds [autoscaling](<../autoscaling.md>), [scale-to-zero](<../scale_to_zero.md>), [point-in-time restore](<../point_in_time_restore.md>), [snapshots](<../snapshots/_index.md>), [maintenance window scheduling](<../updates.md>), [database branching](<../branches/_index.md>), and other enhancements. For more information, see [Lakebase Autoscaling](<../projects.md>).

  Note

  Scale-to-zero is **not enabled by default** for upgraded instances. Unlike new instances, which have scale-to-zero enabled by default with a 24-hour inactivity timeout, upgraded instances require you to manually enable scale-to-zero. See [Scale to zero](<../scale_to_zero.md>).
- **Optimized storage caching.** After the upgrade, Lakebase prioritizes data for your project's root branch in its storage cache, optimizing for query latency. You can prioritize a different branch after the upgrade by marking it as a [protected branch](<../protected_branches.md>).
- **Roles and databases per branch.** Lakebase Autoscaling has a limit of 500 Postgres roles and 500 databases per branch. Lakebase Provisioned had no such limit. The upgrade completes normally for instances that exceed these limits, but you cannot create additional roles or databases afterward. If you believe your instance is affected, contact your account team or Azure Databricks Support.
- **Paused instances.** After the upgrade, connecting to a paused instance returns the error `The endpoint has been disabled. Enable it using the API and retry`. To restore access, re-enable the compute by setting `spec.disabled: false` with `update_mask=spec.disabled`. See [Disable or enable a compute](<../manage_computes/_index.md>).
- **Pricing.** Lakebase GA pricing applies after the upgrade. With elastic compute replacing fixed-size instances, most customers see a reduction in compute costs. Lakebase Autoscaling also includes always-on compute pricing. For current rates, see the [Lakebase pricing page](https://www.databricks.com/product/pricing/lakebase).
- **Feature Store and Model Serving.** Databricks Online Feature Stores are backed by Lakebase Autoscaling. Your existing feature serving and model serving workloads continue working with no action required. The `create_online_store` and `update_online_store` interfaces need no changes for online stores you manage through the Feature Engineering client. See [Feature Store and Model Serving](<../feature_store.md>).
- **Databricks Apps.** Apps that use a Lakebase `database` resource continue to work after the upgrade. Connection details, environment variables, and Postgres roles are unchanged. Do not change `database` to `postgres` in your app configuration. Doing so creates a new Postgres role and breaks access to existing data. For new apps, use `app.resources.postgres`. See [Add a Lakebase resource to a Databricks app](<../../19_Apps/lakebase.md>).
- **Agents on Model Serving.** Agents with Lakebase connections continue to work after the upgrade. Azure Databricks recommends migrating agents to Databricks Apps to take advantage of Autoscaling features. See [Migrate an agent from Model Serving to Databricks Apps](<../../13_Develop_agents/migrate_agent_to_apps/_index.md>).

To request an expedited upgrade or if you have questions, contact your account team or Azure Databricks Support.

## Additional resources

- [Lakebase](<../projects.md>)
- [Connection strings](<../connection_strings.md>) and [About authentication](<../authentication/_index.md>)
- [Create a project](<../manage_projects.md#create-projects>)
