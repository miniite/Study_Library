---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/high_availability/02_Failover_behavior"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# High availability - Failover behavior

[← How high availability works](<01_How_high_availability_works.md>) · [Connection strings →](<03_Connection_strings.md>) · section 2/4 of [High availability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - High availability pairs a primary compute with secondary compute instances across availability zones for automatic failover and high availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Automatic failover

Lakebase monitors primary compute health continuously. If the primary becomes unavailable, failover is triggered automatically.

Failover preserves all committed transactions.

![Failover phases: Normal operation, primary unavailable after detection, failover in progress with promotion, then service restored with same connection string and no data loss](<../../_media/ha_failover_phases_b6f1b6_507a1e.png>)

After failover, the primary connection string (`{endpoint-id}.database.{region}.databricks.com`) automatically routes to the newly promoted compute instance. Applications don't need to change their connection configuration, but existing connections are terminated during failover and must reconnect. Applications with retry logic handle this automatically.

### Failover with read-only access enabled

When **Allow access to read-only compute instances** is enabled and a failover occurs, the promoted secondary becomes the new primary and stops serving reads. If you have two or more readable secondaries, read traffic on the `-ro` connection string continues at reduced capacity until a replacement is provisioned. If you have only one, reads are fully interrupted until the replacement is ready.
