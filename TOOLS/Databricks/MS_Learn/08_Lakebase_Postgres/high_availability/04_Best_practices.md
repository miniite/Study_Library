---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/high_availability/04_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# High availability - Best practices

[← Connection strings](<03_Connection_strings.md>) · [overview ↑](<_index.md>) · section 4/4 of [High availability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - High availability pairs a primary compute with secondary compute instances across availability zones for automatic failover and high availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/high-availability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Following these practices helps your application stay resilient and available during failover events.

| Practice | Details |
| --- | --- |
| **Implement connection retry logic** | Active connections are terminated during failover. Connections to the failed primary may hang until timed out — configure TCP keepalives or a connection timeout in your driver to detect failure promptly. Connections to the secondary being promoted are actively terminated, returning an error immediately. Applications with retry logic reconnect automatically within seconds. |
| **Configure secondary count for your use case** | Each secondary compute instance represents pre-allocated hardware reserved for failover. Reducing your secondary count means less failover capacity and fewer availability zones covered. One secondary compute instance provides failover coverage. If you enable readable secondaries, configure two or more. With only one, reads are fully interrupted during a failover until a replacement is provisioned. |
| **Avoid overloading secondary compute instances** | The service may restart a secondary compute instance that is overloaded or falling behind. Monitor query load and connection counts, and increase CU size if you observe sustained high utilization. |

## Service Level Agreement

Lakebase provides a Service Level Agreement (SLA).

Lakebase offers a 99.99% Monthly Uptime Percentage SLA for Lakebase Endpoints configured in zone-redundant high availability mode, and a 99.9% Monthly Uptime Percentage SLA for Single Compute Lakebase Endpoints. For details on the SLA, see [Service Level Agreements (SLA) for Online Services](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services).

## Additional resources

- [Manage high availability](<../manage_high_availability/_index.md>) to enable and configure high availability
- [Autoscaling](<../autoscaling.md>) for details about CU sizing and autoscaling ranges
- [Connection strings](<../connection_strings.md>) for complete connection string reference
