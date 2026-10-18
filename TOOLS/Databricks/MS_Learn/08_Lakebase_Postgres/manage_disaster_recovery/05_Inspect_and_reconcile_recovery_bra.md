---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_disaster_recovery/05_Inspect_and_reconcile_recovery_bra"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage disaster recovery - Inspect and reconcile recovery branches

[← Fail back to your original region](<04_Fail_back_to_your_original_region.md>) · [overview ↑](<_index.md>) · section 5/5 of [Manage disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Enable disaster recovery on a Lakebase project, trigger a failover or failback, and inspect recovery branches after an outage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Recovery branches live on the original primary project, so you inspect them in the original Primary Workspace. When a project has recovery branches, its **Branches** page shows a banner reporting how many recovery branches exist from a recent failover, with a prompt to inspect their data divergence. Select **View project branches** to see them. Recovery branches are only surfaced when divergence is detected.

On the **Branches** page, a recovery branch appears with the name of the branch it diverged from, plus a `-recovery` suffix. Its status tag shows where it is in the sync process:

- **Pending home sync**: the branch hasn't replicated back to its home region yet, so divergence can't be determined. Hovering over the tag explains that inspection is premature. This is the state right after a failover, before failback. Wait for the branch to sync.
- **Inspect**: the branch has synced back to its home region and is ready to reconcile.

Once a recovery branch shows **Inspect**:

1. In the original primary project, open the **Branches** page.
2. Query the recovery branch to find the transactions that didn't replicate to the Secondary before the outage. A recovery branch is a regular branch, so you query it the same way you query any other branch.
3. Reconcile the data manually. Lakebase doesn't automatically merge a recovery branch back into your production branch, because only you know how the data diverged. See [How to reconcile](#how-to-reconcile).
4. Delete the recovery branch when you're done.

Recovery branches are never automatically deleted. Lakebase preserves the divergence history until you delete the branch yourself.

### How to reconcile

A recovery branch holds your data as it existed on the original Primary at the moment of failover, including the transactions that hadn't replicated yet. Your production branch holds the data that did replicate and any writes made after failover. Reconciliation means finding what's only on the recovery branch and deciding what to do with it.

The recovery branch and your production branch are separate databases with their own endpoints, so you compare them rather than query across them. A few ways to find the divergent data:

- **Look at the most recent rows.** The unreplicated transactions are the last ones written before the outage, so recent rows are where divergence concentrates. If your tables have a timestamp column, query the recovery branch for rows written in the minutes leading up to the failover.
- **Compare high-water marks.** For tables with a sequence or incrementing ID, compare the maximum value on the recovery branch against your production branch. A higher value on the recovery branch points to rows that never replicated.
- **Compare row counts.** A table with more rows on the recovery branch than on production has unreplicated inserts to investigate.

Once you've identified the divergent rows, decide per table how to reconcile them: reinsert missing rows into production, reapply updates, or intentionally discard changes you don't want.

## Disable disaster recovery

A Project Admin disables disaster recovery from the primary project, in the Primary Workspace, the same place you enabled it.

1. In the Primary Workspace, open your project and select **Settings**.
2. In the **Cross-Workspace Replication** section, select **Disable replication**.

![The Cross-Workspace Replication section of a Lakebase project's Settings page, showing the Disable replication button next to Save and Enable](<../../_media/lakebase_dr_disable_replication_b31e43_bdb974.png>)

Disabling deletes the replication group and stops replication. Afterward, you keep access to the project in the Primary Workspace only. The secondary project is removed from the Secondary Workspace.

## Additional resources

- [Disaster recovery](<../disaster_recovery/_index.md>) — concepts, failover behavior, and what's not supported
- [High availability](<../high_availability/_index.md>) — automatic in-region failover
- [Manage project permissions](<../manage_project_permissions/_index.md>) — the `CAN_MANAGE` ACL required to manage disaster recovery
