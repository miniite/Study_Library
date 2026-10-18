---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery/09_Fail_over_and_fail_back"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery - Fail over and fail back

[← Monitor replication](<08_Monitor_replication.md>) · [Limitations →](<10_Limitations.md>) · section 9/11 of [Managed disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The same procedure covers planned failovers (DR tests, scheduled maintenance) and unplanned failovers (a regional outage). To fail back, repeat the procedure with the regions reversed.

When you trigger a failover, Azure Databricks:

- Points the stable URL, if attached, to the new primary region.
- Reverses the direction of replication.
- Pauses job schedules in the former primary.
- Transitions the failover group through `FAILING_OVER` to `INITIAL_REPLICATION`.

To fail over:

1. Notify your team that a failover is starting.
2. For a planned failover only:

   1. In the primary workspace, terminate all running clusters and stop all SQL warehouses.
   2. Confirm that writes to the primary have stopped, then wait for replication to catch up. To check, open the failover group's detail page and confirm the **replication point** is within a few seconds of the time you stopped writes.
3. In the account console, click **Resilience** → **Failover groups**, then click the failover group's name.
4. Click **Fail over**.
5. Select the new primary region and confirm. The failover completes in minutes.
6. In the new primary, start the compute that was running before the failover. Replicated clusters and SQL warehouses arrive in the new primary in `TERMINATED` and `STOPPED` state, respectively.
7. Manually resume the job schedules you need in the new primary. The former primary's schedules are already paused.

Clients connected through the stable URL continue working after the failover. Repoint clients that still use the original workspace URL to either the stable URL or the new primary's workspace URL.

Important

In an unplanned failover, data written to the primary after the last replication point might be lost. Confirm that any loss falls within your RPO target.

Tip

Test failover regularly, such as once per quarter, so your team is familiar with the procedure before an actual outage.

## Tear down managed DR

1. In the account console, click **Resilience** → **Failover groups**, then click the failover group's name and delete it. You cannot turn off Mission Critical while a failover group is active on the workspace.
2. To stop billing at the Mission Critical rate, turn off Mission Critical on each workspace from the **Add-ons** tab.
