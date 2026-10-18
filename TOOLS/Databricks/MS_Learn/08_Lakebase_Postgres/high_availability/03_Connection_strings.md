---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/high_availability/03_Connection_strings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# High availability - Connection strings

[← Failover behavior](<02_Failover_behavior.md>) · [Best practices →](<04_Best_practices.md>) · section 3/4 of [High availability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - High availability pairs a primary compute with secondary compute instances across availability zones for automatic failover and high availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Connect** dialog shows both connection strings with their current compute status:

| Compute option in Connect dialog | Connection string | Use for |
| --- | --- | --- |
| `Primary (name) ● Active` | `{endpoint-id}.database.{region}.databricks.com` | All writes; reads that must hit the current primary |
| `Secondary (name) ● Active RO` | `{endpoint-id}-ro.database.{region}.databricks.com` | Read offload to secondary compute instances (only available when **Allow access to read-only compute instances** is enabled) |

The primary connection string always routes to the current primary, including after a failover.

Each compute instance also has its own direct connection string, accessible from the **Computes** tab via the actions menu (⋮) on each row. Direct connections are intended for troubleshooting individual compute instances, not for application use. Direct connection strings are per-compute and may change when secondaries are added, removed, or promoted.

## High availability limits

| Limit | Value |
| --- | --- |
| Compute instances | 2, 3, or 4 (1 primary + 1–3 secondary compute instances) |
| Autoscaling range (max − min) | ≤ 16 CU between minimum and maximum |
| Scale to zero | Not available for compute instances in a high availability configuration |
