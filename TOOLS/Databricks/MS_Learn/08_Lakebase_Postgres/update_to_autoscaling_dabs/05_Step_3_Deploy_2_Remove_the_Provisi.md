---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_dabs/05_Step_3_Deploy_2_Remove_the_Provisi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your bundle to use Autoscaling resources - Step 3 (Deploy 2): Remove the Provisioned resources from bundle state

[← Step 2 (Deploy 1): Adopt the Autoscaling resources](<04_Step_2_Deploy_1_Adopt_the_Autoscal.md>) · [What's possible after updating your bundle →](<06_What_s_possible_after_updating_you.md>) · section 5/6 of [Update your bundle to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Update an existing Databricks Asset Bundle from Lakebase Provisioned to Lakebase Autoscaling resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After the deploy in step 2 completes without errors, drop the Provisioned declarations from the bundle.

For each Provisioned resource, run `bundle deployment unbind`. The next deploy then stops tracking the Provisioned resource without destroying it:

```bash
databricks bundle deployment unbind orders_synced
databricks bundle deployment unbind cat
databricks bundle deployment unbind child
databricks bundle deployment unbind root
```

Then remove the `database_instances` (both the `root` and `child` entries), `database_catalogs`, and `synced_database_tables` blocks from your bundle YAML and redeploy:

```bash
databricks bundle deploy
```

The bundle no longer tracks the Provisioned resources. The data stays. The Autoscaling resources you adopted in step 2 now manage your database entirely.

Note

`unbind` removes the Provisioned resources from bundle tracking without deleting them, so your database keeps running.

## Postgres roles and databases

Postgres roles and databases that exist in your database are preserved when you update your bundle. They are not affected by the migration.

To manage Postgres roles and databases as bundle resources, see [Declarative Automation Bundles resources reference](<../../23_Developers/resources/_index.md>). If you use Terraform to manage Lakebase infrastructure, see [Update your Terraform configuration to use Autoscaling resources](<../update_to_autoscaling_terraform/_index.md>).

## Databricks Apps

If your app uses a Lakebase `database` resource, it continues to work after the upgrade. Connection details, environment variables, and Postgres roles are unchanged.

Warning

Do not change a `database` resource to `postgres` in your app configuration. The `database` and `postgres` resource types create separate Postgres roles. Changing the type creates a new role and breaks your app's access to existing data.

For new apps that connect to an Autoscaling project, use `app.resources.postgres`. See [Add a Lakebase resource to a Databricks app](<../../19_Apps/lakebase.md>).
