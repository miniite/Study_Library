---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_disaster_recovery/03_Trigger_a_failover"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage disaster recovery - Trigger a failover

[← Enable disaster recovery](<02_Enable_disaster_recovery.md>) · [Fail back to your original region →](<04_Fail_back_to_your_original_region.md>) · section 3/5 of [Manage disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Enable disaster recovery on a Lakebase project, trigger a failover or failback, and inspect recovery branches after an outage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Project Admin triggers a failover from the Secondary Workspace, so you can start it even when the primary region is unavailable. Failover is immediate: Lakebase promotes the Secondary to be the new Primary and stops accepting writes on the original Primary.

To trigger a failover:

1. In the Secondary Workspace, open the secondary project and go to its **Project dashboard**.
2. Under **Project settings**, select **Promote secondary**.
3. In the **Promote** dialog, select **Failover**. Failover promotes this copy immediately. Transactions that hadn't replicated to this Workspace yet aren't promoted with it. Lakebase preserves them as a [recovery branch](#recovery-branches) that you reconcile later, after failback.
4. Select **I confirm I want to promote this project and this operation may cause downtime**, then select **Promote**.

Failover involves downtime. The original Primary stops accepting writes immediately, and the new Primary is unavailable until it starts compute and becomes queryable. Your application stays down until you configure it to connect to the new Primary using the new Primary's connection string. Specifically, after a failover:

- The secondary project becomes the new Primary. Lakebase activates its regional endpoints and starts compute for each branch, using the branch configuration copied from the original Primary.
- The original Primary stops accepting writes. When its Workspace is available, Lakebase shuts down its compute. Any [synced tables or Lakebase CDF pipelines](<../disaster_recovery/04_What_s_not_supported.md#lakehouse-integrations-on-failover>) on it are terminated.
- Your application must reconnect to the new Primary's endpoint. Each region has its own endpoints, so update your application's connection configuration and get a new authentication token before resuming traffic. Get the new Primary's connection string and token from the **Connect** dialog in the secondary project. See [Connect to your database](<../connect_overview.md>).

You can trigger a failover at any time, not only during an actual outage. Use this to run DR drills and rehearse your reconnection process, updating your application's connection string and getting a new token, so it's proven before a real outage.
