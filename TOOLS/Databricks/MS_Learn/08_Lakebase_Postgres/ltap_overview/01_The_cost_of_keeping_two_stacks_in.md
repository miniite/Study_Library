---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/ltap_overview/01_The_cost_of_keeping_two_stacks_in"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# LTAP architecture - The cost of keeping two stacks in sync

[← overview](<_index.md>) · [How LTAP unifies data at the storage layer →](<02_How_LTAP_unifies_data_at_the_stora.md>) · section 1/5 of [LTAP architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how the LTAP architecture serves OLTP and OLAP on one logical copy of Lakebase data, without ETL, replicas, or CDC pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Applications split their data work into two kinds of workload. Transactional (OLTP) workloads act on a few rows at a time and need the full contents of those rows fast, such as processing a payment or returning an API result. Analytical (OLAP) workloads look for insights across large datasets, often aggregating and joining many rows, such as forecasting sales or detecting fraud. These patterns pull in opposite directions: OLTP needs constant low-latency reads and writes on individual rows, while OLAP needs to scan and aggregate across large volumes of data. For decades, the answer was two separate systems: a transactional database for the application, and a data warehouse or lakehouse for analytics.

Bridging those two stacks is the expensive part. Keeping them in sync means running change data capture (CDC), streaming pipelines, and read replicas whose only job is to copy data from one system to the other. That infrastructure is fragile, it adds latency between when data is written and when it can be analyzed, and it competes for resources with the primary transactional database. As applications and AI agents increasingly need analytics on the freshest transactional data, this gap slows teams down. Copying data between two systems also creates governance risk: lineage can break as data moves, which makes obligations like GDPR takedown requests harder to satisfy.
