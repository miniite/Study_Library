---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/scale_to_zero"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/scale-to-zero"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scale to zero

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/scale-to-zero)

<!-- explainer:start -->
> **From Microsoft Learn** - Scale to zero automatically suspends inactive computes to minimize costs while maintaining quick reactivation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/scale-to-zero](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/scale-to-zero); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scale to zero automatically suspends your Lakebase compute after a period of inactivity, minimizing costs for databases that aren't continuously active. This feature is particularly valuable for development, testing, and staging environments, as well as production databases with predictable idle periods.

When scale to zero is enabled:

- Your compute automatically suspends after a period of inactivity. The inactivity timeout defaults to 24 hours and can be set between 60 seconds and 7 days
- You pay only for active compute time, not for idle periods
- The compute automatically reactivates within a few hundred milliseconds when you run a new query

This diagram illustrates scale to zero behavior alongside autoscaling, showing an inactive period followed by automatic suspension until the database is accessed again.

![Scale to zero visualization](<../_media/scale_to_zero_visualization_3c6901_5782a5.png>)

Scale to zero works independently from autoscaling. Autoscaling adjusts compute resources during active periods based on workload demand. Scale to zero suspends the compute entirely during inactivity, reducing compute costs to zero.

## How scale to zero works

### Automatic suspension

When your compute remains idle (receiving no queries or connections) for the configured timeout period, Lakebase automatically suspends it. During suspension:

- The compute consumes no resources and incurs no compute costs
- Your data remains safely stored and available
- Connection strings and credentials remain valid
- The compute endpoint remains accessible but inactive

### Automatic reactivation

When a new query or connection request arrives at a suspended compute, Lakebase automatically reactivates it. The reactivation process:

- Requires no manual intervention
- Transparently handles the connection request after becoming active
- Restores the compute to its configured minimum size (if autoscaling is enabled)

Applications should implement connection retry logic to handle the brief reactivation period gracefully.

### Timeout configuration

You configure the scale-to-zero timeout to control how quickly a compute suspends after becoming idle. You can set it between 60 seconds (1 minute) and 7 days. The timeout determines the balance between:

- **Shorter timeouts (on the order of minutes)**: Faster suspension reduces costs but might cause more frequent reactivations for intermittent workloads
- **Longer timeouts (hours to days)**: Fewer reactivations improve user experience for sporadic activity. The default 24-hour timeout is suitable for most production databases. You can extend the window up to the 7-day maximum when you want the compute to stay active longer during idle stretches.

## Scale to zero benefits

- **Cost reduction:** By suspending inactive computes, you pay only for actual usage time. A development database used 8 hours per day costs one-third as much as an always-active compute.
- **Flexible deployment:** Scale to zero enables cost-effective deployment of multiple environments. You can maintain separate development, testing, staging, and preview environments without incurring 24/7 compute costs for each.
- **No manual management:** The system automatically handles suspension and reactivation, eliminating the need to manually start and stop computes based on usage patterns.
- **Preserved configuration:** All compute settings, connection details, and database configurations remain intact during suspension. When the compute reactivates, it resumes with the same configuration.

## Configure scale to zero

Scale to zero is available for computes of 32 CU or smaller. For an autoscaling compute, the maximum size must be 32 CU or smaller. Larger computes can't use scale to zero, and attempting to enable it returns an error.

For an eligible compute, you can turn scale to zero on or off. When turned on, you configure the inactivity timeout that triggers suspension. The default is 24 hours, and the allowed range is 60 seconds through 7 days.

The default 24-hour timeout works well for most databases, reducing costs during extended idle periods while keeping reactivations infrequent. If your workload requires continuous availability with no startup latency, turn off scale to zero for that compute. For development branches, shorter timeouts such as 30 minutes reduce costs further.

For detailed instructions on configuring scale-to-zero settings, see [Manage computes](<manage_computes/_index.md>).

## Common scale to zero scenarios

### Development and testing environments

Development branches for testing schema changes, validating data pipelines, or experimenting with new features typically see intermittent activity. Scale to zero automatically suspends these computes during evenings, weekends, and between work sessions, significantly reducing costs.

### Staging and preview environments

Staging environments used for pre-deployment validation or preview environments created for pull requests often remain idle between testing cycles. Scale to zero ensures these environments consume resources only during active testing periods.

### Agents and applications with idle periods

Agents, chatbots, or internal tools that serve specific business hours or have predictable downtime patterns can benefit from scale to zero. The compute suspends during off-hours and reactivates automatically when users return.

### Multi-tenant application databases

Applications serving multiple customers can use scale to zero for tenant-specific databases. Computes for inactive tenants suspend automatically, reducing aggregate compute costs across all tenants.

## Important considerations

### Session context reset

When a compute suspends and later reactivates, the session context resets. This includes:

- In-memory statistics and cache contents
- Temporary tables and prepared statements
- Session-specific configuration settings
- Connection pools and active transactions

If your application requires persistent session data, consider turning off scale to zero to maintain continuous compute availability.

### Startup latency

The brief reactivation period (typically a few hundred milliseconds) might impact user experience for the first query after suspension. For applications requiring immediate response times, you can:

- Turn off scale to zero for always-available computes
- Implement application-level connection warming
- Use longer timeout periods to reduce reactivation frequency

### Production branch behavior

When you create a project, the `production` branch is created with scale to zero enabled by default, with a 24-hour inactivity timeout. You can adjust the timeout or turn off scale to zero for the production branch if your workload requires continuous availability.

## Scale to zero and autoscaling

Scale to zero complements [autoscaling](<autoscaling.md>) to optimize both performance and costs:

- **During active periods:** Autoscaling adjusts compute size based on workload demand within your configured range, scaling up during high activity and down during lighter loads.
- **During inactive periods:** After the scale-to-zero timeout, the compute suspends entirely and compute costs drop to zero regardless of the configured autoscaling range.
- **When reactivated:** The compute restarts at the minimum autoscaling size (if autoscaling is enabled), and autoscaling then adjusts resources based on the new workload.

This combination maximizes efficiency: autoscaling optimizes resource usage during activity, while scale to zero eliminates costs during inactivity.

## Next steps

- **Configure scale-to-zero settings**: Learn how to enable, adjust, or turn off scale to zero for your computes. See [Scale to zero](<manage_computes/_index.md>).
- **View compute metrics**: See how metrics reflect inactive compute periods and scale-to-zero behavior. See [Metrics dashboard](<metrics/_index.md>).
- **Autoscaling**: Understand how computes adjust resources during active periods. See [Autoscaling](<autoscaling.md>).
- **Database branches**: Create isolated database environments for development and testing. See [Branches](<branches/_index.md>).
