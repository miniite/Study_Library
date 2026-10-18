---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/medallion/05_Power_analytics_with_the_gold_laye"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is the medallion lakehouse architecture? - Power analytics with the gold layer

[← Validate and deduplicate data in the silver layer](<04_Validate_and_deduplicate_data_in_t.md>) · [overview ↑](<_index.md>) · section 5/5 of [What is the medallion lakehouse architecture?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to use the medallion architecture to create a reliable and optimized data architecture and maximize the usability of data in a lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The gold layer represents highly refined views of the data that drive downstream analytics, dashboards, ML, and applications. Gold layer data is often highly aggregated and filtered for specific time periods or geographic regions. It contains semantically meaningful datasets that map to business functions and needs.

The gold layer:

- Consists of aggregated data tailored for analytics and reporting.
- Aligns with business logic and requirements.
- Is optimized for performance in queries and dashboards.

### Align with business logic and requirements

The gold layer is where you'll model your data for reporting and analytics using a dimensional model by establishing relationships and defining measures. Analysts with access to data in gold should be able to find domain-specific data and answer questions.

Because the gold layer models a business domain, some customers create multiple gold layers to meet different business needs, such as HR, finance, and IT.

### Create aggregates tailored for analytics and reporting

Organizations often need to create aggregate functions for measures like averages, counts, maximums, and minimums. For example, to answer questions about weekly bookings and revenue, you could create a materialized view called `weekly_bookings` that preaggregates this data so analysts and others don't need to recreate frequently used materialized views.

```sql
CREATE OR REPLACE MATERIALIZED VIEW main.example_output.weekly_bookings AS
SELECT date_trunc('week', check_in) AS week,
       property_id,
       status,
       count(*) AS total_bookings,
       sum(total_amount) AS total_revenue
FROM samples.wanderbricks.bookings
GROUP BY week, property_id, status
```

### Optimize for performance in queries and dashboards

Optimizing gold-layer tables for performance is a best practice because these datasets are frequently queried. Large amounts of historical data are typically accessed in the sliver layer and not materialized in the gold layer.

### Control costs by adjusting the frequency of data ingestion

Control costs by determining how frequently to ingest data.

| Data ingestion frequency | Cost | Latency | Declarative examples |
| --- | --- | --- | --- |
| Continuous incremental ingestion | Higher | Lower | - Streaming Table using `spark.readStream` to ingest from cloud storage or message bus. - The pipeline that updates this streaming table runs continuously. - Structured Streaming code using `spark.readStream` in a notebook to ingest from cloud storage or message bus into a Delta table. - The notebook is orchestrated using an Azure Databricks job with a continuous job trigger. |
| Triggered incremental ingestion | Lower | Higher | - Streaming Table ingesting from cloud storage or message bus using `spark.readStream`. - The pipeline that updates this streaming table is triggered by the job's scheduled trigger or a file arrival trigger. - Structured Streaming code in a notebook with a `Trigger.Available` trigger. - This notebook is triggered by the job's scheduled trigger or a file arrival trigger. |
| Batch ingestion with manual incremental ingestion | Lower | Highest, because of infrequent runs. | - Streaming Table ingest from cloud storage using `spark.read`. - Does not use Structured Streaming. Instead, use primitives like partition overwrite to update an entire partition at one time. - Requires extensive upstream architecture to set up the incremental processing, which allows for a cost similar to Structured Streaming reads/writes. - Also requires partitioning source data by a `datetime` field and then processing all records from that partition into the target. |
