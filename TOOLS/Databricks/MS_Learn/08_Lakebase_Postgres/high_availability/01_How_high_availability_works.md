---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/high_availability/01_How_high_availability_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# High availability - How high availability works

[← overview](<_index.md>) · [Failover behavior →](<02_Failover_behavior.md>) · section 1/4 of [High availability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - High availability pairs a primary compute with secondary compute instances across availability zones for automatic failover and high availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A **[Lakebase endpoint](https://learn.microsoft.com/en-us/azure/databricks/resources/glossary#l)** is the database address your application connects to. A high availability endpoint exposes two connection strings:

- **Primary** (`{endpoint-id}.database.{region}.databricks.com`) — your main read/write connection. Use this in every application that connects to your database. After a failover, it automatically routes to whichever compute is now primary.
- **Secondary** (`{endpoint-id}-ro.database.{region}.databricks.com`) — only available when **Allow access to read-only compute instances** is enabled. Secondary compute instances exist primarily as failover standbys; enabling read access lets you additionally route read queries across them.

Both connection strings are available from the **Connect** dialog on your endpoint.

Behind these connection strings, a high availability endpoint always has exactly one **Primary** compute instance and one to three **Secondary** compute instances. The primary handles all read/write traffic. Secondary compute instances run in different availability zones and are promoted to become the primary in the event of a failure.

Each secondary compute instance has an **Access** setting that determines whether it also serves read traffic:

| Secondary access | What it does |
| --- | --- |
| **Read-only** | Secondary compute instance serves reads via the `-ro` connection string and can be promoted as primary as needed |
| **Disabled** | Secondary compute instance is active and ready for failover, but doesn't serve read traffic |

You control this with the **Allow access to read-only compute instances** setting on the endpoint, which you can access in the **Edit compute** drawer. When enabled, all secondary compute instances serve reads; when disabled, they are on standby for failover only. In both cases, compute hardware is already allocated and running: promotion requires no new provisioning, so your failover capacity is reserved regardless of demand in the availability zone.

![Computes tab showing Primary (Read/Write) and three secondary compute instances (Read-only)](<../../_media/ha_computes_tab_9cfb86_d6dfe9.png>)

The Computes tab shows each compute instance's **Role** (Primary or Secondary), **Status**, and **Access** level at a glance.

### AZ distribution

Lakebase distributes the primary and secondary compute instances across availability zones, reducing the risk that a single AZ failure affects both the primary and all secondary compute instances.

### Autoscaling in high availability

All compute instances in a high availability configuration share the same autoscaling range. The maximum spread between your minimum and maximum CU is 16 CU, the same limit as standalone compute instances.

Secondary compute instances are always scaled to at least the same CU size as the primary, ensuring your database capacity stays consistent after a failover.

Scale to zero is not available for compute instances in a high availability configuration. You can manually pause all compute instances, but your endpoint will be unavailable while paused.

### Secondary compute instances vs. standalone read replicas

Secondary compute instances and standalone read replicas are different features that can coexist on the same branch:

| Attribute | Secondary compute instances | Standalone read replicas |
| --- | --- | --- |
| Purpose | Failover + optional read offload | Read offload only |
| Added via | High availability configuration | Add Read Replica |
| Participates in failover | Yes | No |
| Connection string | `-ro` on the primary endpoint | Own separate endpoint |
| Sizing | Shared with primary (endpoint-level) | Sized independently |

When you need both high availability and additional read capacity beyond what your secondary compute instances provide, you can combine both features on the same branch. See [Read replicas](<../read_replicas.md>).
