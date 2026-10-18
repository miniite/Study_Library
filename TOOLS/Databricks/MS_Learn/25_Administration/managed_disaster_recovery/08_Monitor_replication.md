---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery/08_Monitor_replication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery - Monitor replication

[← Deploy with Databricks Asset Bundles and Terraform](<07_Deploy_with_Databricks_Asset_Bundl.md>) · [Fail over and fail back →](<09_Fail_over_and_fail_back.md>) · section 8/11 of [Managed disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Failover groups** tab shows each failover group's current state, replication point, and any active errors. Possible states:

| State | Meaning |
| --- | --- |
| `CREATING` | The failover group is being provisioned. |
| `INITIAL_REPLICATION` | The first replication cycle is in progress. Failover is not yet available. |
| `ACTIVE` | Replication is in steady state. Failover is available. |
| `FAILING_OVER` | A failover is in progress. |
| `FAILOVER_FAILED`, `CREATION_FAILED`, `DELETION_FAILED` | The operation did not complete. Check the failover group's status details for guidance. |

Select a failover group's name to open its detail page. Replication runs continuously, but the replication point shows the last time *all* in-scope resources were copied together. Individual resources might be more current, but **not all** data after the replication point might exist in the secondary and can be lost during failover.

When a replication point is shown, everything that is not covered by an error has been replicated up to that point. During initial replication, before the first replication point exists, the failover group can still show blocking errors, but it does not yet measure completeness. Asset types that managed DR does not support at all do not appear in the `system.replication.states` system table. See [Limitations](#limitations). To verify a specific asset, inspect it in the secondary (see [Set up replication](#set-up)).

To monitor historical RPO trends and see the errors that are blocking replication, query the `system.replication.states` system table. See [Replication system table reference](<../replication.md>). For the most common error classes and how to resolve them, see [Reference](#reference).
