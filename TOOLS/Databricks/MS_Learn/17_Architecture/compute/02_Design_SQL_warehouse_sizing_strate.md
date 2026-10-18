---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/compute/02_Design_SQL_warehouse_sizing_strate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 8: Design compute configuration - Design SQL warehouse sizing strategy

[← Design cluster sizing strategy](<01_Design_cluster_sizing_strategy.md>) · [Design cluster policy strategy →](<03_Design_cluster_policy_strategy.md>) · section 2/8 of [Phase 8: Design compute configuration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Design compute strategy and workspace configuration including cluster sizing, SQL warehouse sizing, policies, and security settings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

While data science teams are usually small, Business Intelligence (BI) use cases often involve thousands of analysts. To support this many users, Azure Databricks SQL uses an auto-scaling mechanism that adds or removes clusters based on three main factors:

- **Query throughput**: How many queries are currently running?
- **Queue size**: How many queries are waiting for a spot?
- **Predicted demand**: The estimated workload for the next two minutes.

Essentially, Azure Databricks adds clusters when it calculates that the current hardware cannot process the existing and upcoming queries quickly enough.

### Choose the right SQL warehouse configuration

Selecting the right setup involves balancing compute size (power) and compute count (concurrency).

**Picking the size (XS to XL)**

The "T-shirt size" of your cluster determines how much compute power is available per query.

- **Small tiers (XS, S)**: Best for simple, fast queries. Most cost-effective for basic dashboards.
- **Large tiers (L, XL)**: Necessary for complex, heavy queries that process massive datasets to prevent performance bottlenecks.

**Picking the count (concurrency)**

The number of compute resources determines how many simultaneous users you can support.

- **Rule of thumb**: Plan for roughly 10 concurrent queries per cluster.
- **High concurrency**: If you have many users running small queries, use many small clusters.
- **Low concurrency**: If you have a few users running massive queries, use a few large clusters.

**Summary**: Increase size to make single queries faster. Increase count to handle more users at the same time.

**Best practices for SQL warehouse sizing**

- Start with serverless SQL warehouses for the fastest startup and simplest management. You still select a warehouse size, but serverless requires no instance-type or infrastructure configuration.
- For classic SQL warehouses, begin with medium size and adjust based on query patterns.
- Monitor query performance and queueing metrics.
- Use multiple warehouses for different use cases (ad-hoc vs reporting).
- Document performance SLAs for different user groups.
