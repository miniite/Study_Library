---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_disaster_recovery/04_Fail_back_to_your_original_region"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage disaster recovery - Fail back to your original region

[← Trigger a failover](<03_Trigger_a_failover.md>) · [Inspect and reconcile recovery branches →](<05_Inspect_and_reconcile_recovery_bra.md>) · section 4/5 of [Manage disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Enable disaster recovery on a Lakebase project, trigger a failover or failback, and inspect recovery branches after an outage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Failback returns your workload to its original region after that region recovers. In the disaster recovery lifecycle, failover is the emergency move that gets you running in the secondary region during an outage; failback is the planned move back once the original region is healthy again, so you can resume your normal topology. Failback is optional. Do it when you want the original region to be the Primary again.

Failback isn't a separate operation: it's a failover run in the opposite direction. Once the original primary region recovers, its project rejoins the replication group as a Secondary and replication resumes from the current Primary back to it. Because you run failback as a planned operation rather than during an outage, you can let replication fully catch up first, then fail back with no data loss (RPO=0). To do this, you stop writes on the current Primary and wait for replication lag to reach zero before promoting, as described in the steps that follow.

The **Promote** dialog also lists **Switchover** as a coming-soon option. Switchover will stop writes on the current Primary, wait for all transactions to replicate, and promote in a single step, so you won't need to stop writes and fail over as separate steps.

To fail back:

1. Stop write traffic on the current Primary so no new transactions are created while the original region catches up. You do this from your application, for example by pausing the writer service or putting the application in read-only or maintenance mode. Lakebase doesn't stop writes for you.
2. Monitor replication lag until it reaches zero, confirming all transactions have replicated to the original region.
3. From the original Primary Workspace, open the project (now acting as the Secondary) and select **Promote secondary** on its dashboard, the same action you used for the failover. In the **Promote** dialog, select **Failover** and confirm.
4. Configure your application to connect to the original Primary using its connection string and a new authentication token. Get these from the **Connect** dialog in the original primary project. See [Connect to your database](<../connect_overview.md>).

After failback:

- The original region is the Primary again, and the other region returns to being an idle Secondary.
- If any transactions didn't replicate before the original outage, Lakebase surfaces them as recovery branches on the original Primary. See [Inspect and reconcile recovery branches](#recovery-branches).
