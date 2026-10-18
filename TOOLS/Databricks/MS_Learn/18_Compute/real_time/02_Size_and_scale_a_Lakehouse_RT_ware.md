---
id: "TOOLS/Databricks/MS_Learn/18_Compute/real_time/02_Size_and_scale_a_Lakehouse_RT_ware"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Real-Time - Size and scale a Lakehouse//RT warehouse

[← Requirements](<01_Requirements.md>) · [Best practices →](<03_Best_practices.md>) · section 2/5 of [Lakehouse Real-Time](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use Lakehouse Real-Time (Lakehouse//RT), a serverless compute type that delivers subsecond SQL read queries on Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakehouse//RT has settings that control performance and cost:

- **Query size** controls the compute available to a single query.
- **Autoscaling** controls how much the warehouse scales out to serve concurrent queries.
- **Auto stop** controls how long an idle warehouse keeps running before it stops.

Query size and autoscaling work differently from the sizing and scaling settings on a serverless SQL warehouse.

### Query size

The query size sets the maximum compute a single query can use, which determines how fast an individual query can run. It also sets the minimum compute the warehouse runs on, and the minimum you are billed for, while the warehouse is up.

You set the query size when you create the warehouse. Choose **Small**, **Medium**, **Large**, or **X-Large**. A larger size gives each query more compute for faster results, at a higher minimum cost.

This setting is similar in concept to the size of a serverless SQL warehouse, which also sets the compute available to a single query.

### Autoscaling

Autoscaling lets a warehouse add compute to serve more concurrent queries, then release it when demand drops. You set the maximum compute the warehouse can scale up to, measured in DBUs.

Autoscaling on Lakehouse//RT differs from cluster scaling on a serverless SQL warehouse in a few ways:

- It is measured in DBUs, not clusters.
- The maximum is independent of query size. You can pair a small query size with a high maximum to get high concurrency without giving each query more compute.
- Lakehouse//RT autoscaling adds and removes just the compute needed, instead of in increments of clusters.

To see how much a warehouse is scaling, use its [monitoring page](<../monitor.md>).

### Auto stop

Auto stop terminates the warehouse after it's idle for a set number of minutes, so an idle warehouse doesn't keep accruing charges. You set the idle timeout when you create the warehouse.

Auto stop on Lakehouse//RT works the same as on a serverless SQL warehouse. For the default and minimum values, see [Configure SQL warehouse settings](<../create/_index.md>).

## Monitor Lakehouse//RT activity

You can monitor Lakehouse//RT queries the same as any query run on a SQL warehouse:

- **Query history:** Lakehouse//RT queries appear in the [query history UI](<../../09_Data_warehousing/query_history.md>) and the [query history system table](<../../25_Administration/query_history/_index.md>).
- **Query profiles:** Open a Lakehouse//RT query in the query history UI to view its [query profile](<../../09_Data_warehousing/query_profile/_index.md>).
- **Monitoring page:** Monitor query throughput, queued queries, and query history on the [monitoring page](<../monitor.md>) for each Lakehouse//RT warehouse.
- **Billing:** Lakehouse//RT usage appears in the billing system tables with a `sku_name` of `Lakehouse_Serverless`.
