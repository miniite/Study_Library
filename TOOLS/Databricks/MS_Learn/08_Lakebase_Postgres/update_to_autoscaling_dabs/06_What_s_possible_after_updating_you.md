---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_dabs/06_What_s_possible_after_updating_you"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your bundle to use Autoscaling resources - What's possible after updating your bundle

[← Step 3 (Deploy 2): Remove the Provisioned resources from bundle state](<05_Step_3_Deploy_2_Remove_the_Provisi.md>) · [overview ↑](<_index.md>) · section 6/6 of [Update your bundle to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Update an existing Databricks Asset Bundle from Lakebase Provisioned to Lakebase Autoscaling resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-dabs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After Autoscaling manages your project, you can do things that weren't available on Provisioned. Some highlights:

- [Branching](<../branches/_index.md>). Create instant, isolated copies of your database for development, testing, or recovery. Includes [protected branches](<../protected_branches.md>) and [point-in-time branching](<../point_in_time_branching.md>).
- [Scale to zero](<../scale_to_zero.md>). Pause compute on inactive branches to save cost.
- [Instant restore](<../point_in_time_restore.md>). Recover to any moment within your retention window (up to 30 days).
- [Read replicas](<../read_replicas.md>). Separate read-only compute endpoints sharing the same storage.
- [Snapshots](<../snapshots/_index.md>). Point-in-time captures of your root branch, manual or scheduled.

For a complete bundle that uses many of these together, see [Manage Lakebase with DABs](<../manage_with_bundles/_index.md>).

Note

To fully decommission a project later, run `databricks bundle destroy`. This cascades to delete the project and its branches and endpoints, and by default soft-deletes the project (retained for 7 days before permanent deletion). See [Clean up resources](<../manage_with_bundles/03_6_Clean_up_resources.md#6-clean-up-resources>) for details, including how to permanently delete immediately with `--purge`.

## Additional resources

- [Upgrade to Autoscaling](<../upgrade_to_autoscaling/_index.md>)
- [Update your Terraform configuration to use Autoscaling resources](<../update_to_autoscaling_terraform/_index.md>)
- [Manage Lakebase with DABs](<../manage_with_bundles/_index.md>)
- [Bundle resources reference](<../../23_Developers/resources/_index.md>)
- [Databricks bundle deployment](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands)
