---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/autoscaling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/autoscaling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Autoscaling

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/autoscaling)

<!-- explainer:start -->
> **From Microsoft Learn** - Autoscaling dynamically adjusts compute resources to match workload demands in real-time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/autoscaling](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/autoscaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Autoscaling dynamically adjusts the amount of compute resources allocated to your Lakebase computes in response to current workload demands. As your application experiences varying levels of activity throughout the day, autoscaling automatically increases compute capacity during peak usage and reduces it during quieter periods, eliminating the need for manual intervention.

This visualization shows how autoscaling works throughout a typical day, with compute resources scaling up or down based on demand to ensure your database has the resources it needs while conserving resources during off-peak times.

![Autoscaling visualization](<../_media/autoscaling_visualization_8ab8d4_f8ff84.png>)

Autoscaling operates within a user-defined range. For example, you might set a compute to scale between 2 and 8 Compute Units (CU), with each CU providing 2 GB of RAM. Your compute automatically adjusts within these limits based on workload, never dropping below the minimum or exceeding the maximum regardless of demand. Autoscaling is available for computes up to 64 CU (128 GB).

## How autoscaling works

### Automatic resource adjustment

When you enable autoscaling and set your minimum and maximum compute sizes, Lakebase continuously monitors your workload and adjusts resources automatically. The system tracks three key metrics to make scaling decisions:

- **CPU load:** Monitors processor utilization to ensure your database has adequate processing power.
- **Memory usage:** Tracks RAM consumption to prevent memory constraints.
- **Working set size:** Estimates your frequently accessed data to optimize cache performance.

Based on these metrics, Lakebase scales your compute up when demand increases and scales down when activity decreases, all while staying within your configured range.

### Scaling boundaries

You define the scaling range by setting minimum and maximum compute sizes. This range provides:

- **Performance guarantees:** The minimum ensures baseline performance even during low activity.
- **Cost control:** The maximum prevents unbounded resource consumption and costs.
- **Automatic optimization:** Within these boundaries, Lakebase handles all scaling decisions.

The difference between your maximum and minimum cannot exceed 16 CU (that is, `max - min ≤ 16 CU`).

### No downtime or manual intervention

Autoscaling adjustments within your configured range happen without requiring compute restarts or connection interruptions. However, changing the minimum or maximum CU configuration may cause a brief interruption to active connections. Once configured, the system operates autonomously, allowing you to focus on your applications rather than infrastructure management.

## Autoscaling benefits

**Cost efficiency:** You only pay for the compute resources you actually use. During off-peak hours, your compute scales down, reducing costs. During peak periods, it scales up to maintain performance.

**Performance optimization:** Your database automatically receives additional resources when workload increases, preventing performance degradation during traffic spikes or intensive operations.

**Predictable costs:** By setting a maximum compute size, you control the upper bound of your compute costs, preventing unexpected expenses from runaway resource consumption.

**Simplified operations:** Autoscaling eliminates the need to manually monitor workload patterns and adjust compute sizes, reducing operational overhead and the risk of human error.

## Configuring autoscaling

To configure autoscaling, set a minimum and maximum compute size. Autoscaling is available for computes up to 64 CU (128 GB). For workloads requiring more than 64 CU, larger fixed-size computes are available.

For detailed instructions on enabling and configuring autoscaling, see [Manage computes](<manage_computes/_index.md>).

## Common autoscaling scenarios

### Agent and application workloads

Agents and interactive applications built on Databricks often experience variable request patterns. Autoscaling ensures your database handles traffic spikes during active user sessions while reducing costs during quiet periods.

For details on connecting Lakebase with Databricks AI and application services, see [Databricks integrations](<lakehouse_integrations.md>).

### Development and testing environments

Development branches for testing schema changes or validating data pipelines typically see intermittent activity. Autoscaling minimizes resources during idle periods while ensuring adequate performance during active development.

### Customer-facing dashboards and applications

Applications delivering analytics or operational insights to end users often have time-of-day usage patterns. Autoscaling automatically adjusts resources to match user activity throughout the day.

## Autoscaling and scale to zero

Autoscaling works in combination with [scale to zero](<scale_to_zero.md>). While autoscaling adjusts resources based on workload demand, scale to zero suspends a compute entirely after a period of inactivity, reducing compute costs to zero during idle periods.

When you configure both features:

1. **Active period:** Autoscaling adjusts compute size based on workload within your defined range.
2. **Inactive period:** After the scale-to-zero timeout, the compute suspends entirely.
3. **Resumed activity:** The compute restarts at the minimum autoscaling size when new queries arrive.

This combination maximizes cost efficiency, particularly for development, testing, or staging environments that experience long idle periods.

Scale to zero is available only when the compute's maximum size is 32 CU or smaller. If you set a maximum larger than 32 CU, you can't enable scale to zero for that compute.

## Autoscaling and high availability

Autoscaling is supported for [high availability endpoints](<high_availability/_index.md>). CU size adjustments apply uniformly to all computes in a high availability configuration — the autoscaling range you configure applies to the primary and all secondaries together.

Two constraints apply when autoscaling is combined with high availability:

- **Secondaries cannot scale below the primary's current CU size.** This ensures secondaries are always ready to take over as primary without a performance gap after promotion.
- **Scale to zero is not available for computes in a high availability configuration.** To reduce costs during inactivity, consider using scale to zero on non-HA branches instead.

## Additional resources

- [Manage computes](<manage_computes/_index.md>) to learn how to enable and configure autoscaling
- [Metrics dashboard](<metrics/_index.md>) to view CPU, RAM, and working set size metrics
- [Scale to zero](<scale_to_zero.md>) to understand how computes can suspend during inactivity
- [High availability](<high_availability/_index.md>) to understand how autoscaling works in a high availability configuration
- [Database branches](<branches/_index.md>) to learn about creating isolated database environments
- [Integrations](<lakehouse_integrations.md>)
