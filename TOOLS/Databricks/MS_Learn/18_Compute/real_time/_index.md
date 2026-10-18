---
id: "TOOLS/Databricks/MS_Learn/18_Compute/real_time"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Real-Time

**Learn page, split into 5 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Lakehouse Real-Time (Lakehouse//RT), a serverless compute type that delivers subsecond SQL read queries on Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Reach out to your Databricks account team to enable this feature in your account.

Lakehouse//RT is in active development. Performance characteristics and the supported feature set will change before general availability.

Lakehouse Real-Time (Lakehouse//RT) is a serverless compute built for low-latency, high-concurrency use cases, such as serving analytical data to custom applications, running operational analytics, or powering BI dashboards that require sub-second responses for hundreds to thousands of concurrent users.

Lakehouse//RT offers sub-second latency on SQL read queries against your Unity Catalog tables that use Delta Lake or Apache Iceberg formats in cloud storage. You create and manage Lakehouse//RT much like you do other SQL warehouses. A workspace admin or privileged user creates one or more per workspace and assigns permissions to users.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Size and scale a Lakehouse//RT warehouse](<02_Size_and_scale_a_Lakehouse_RT_ware.md>)
3. [Best practices](<03_Best_practices.md>)
4. [Supported features](<04_Supported_features.md>)
5. [Limitations](<05_Limitations.md>)
