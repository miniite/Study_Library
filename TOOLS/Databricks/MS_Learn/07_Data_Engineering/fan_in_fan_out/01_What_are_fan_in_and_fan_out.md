---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/fan_in_fan_out/01_What_are_fan_in_and_fan_out"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fan-in and fan-out architecture in Lakeflow pipelines - What are fan-in and fan-out?

[← overview](<_index.md>) · [Implement fan-in with append flows →](<02_Implement_fan_in_with_append_flows.md>) · section 1/3 of [Fan-in and fan-out architecture in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Implement fan-in and fan-out patterns in Lakeflow pipelines with append flows, for loops, independent flows, and foreach\_batch\_sink for custom routing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Fan-in** is an architectural pattern where data from multiple sources is ingested and processed within a single pipeline.

![Fan-in architecture, showing multiple source datasets merging into a single output dataset.](<../../_media/fan_in_653a4d_3062e5.png>)

Sources can include:

- Real-time event streams (for example, Kafka and Kinesis)
- Cloud storage (for example, S3, ADLS, and Google Cloud Storage)
- Relational databases (for example, PostgreSQL, MySQL, and Snowflake)
- IoT devices (for example, sensors, logs, and APIs)

By consolidating diverse data streams into a single processing layer, fan-in enables consistent transformation, deduplication, and data enrichment before data moves downstream.

**Fan-out** follows a one-to-many approach, routing a single processed data stream to multiple destinations.

![Fan-out architecture, showing a single source dataset being transformed / written out to multiple output datasets.](<../../_media/fan_out_4b88d7_17c17f.png>)

Destinations can include:

- Delta tables for structured storage
- Real-time alerting systems for anomaly detection
- Machine-learning models for predictive analytics
- Data warehouses for reporting and analytics
- Message queues for asynchronous communication and decoupled processing

This pattern ensures that each downstream system receives data in the required format, allowing organizations to integrate streaming data into various business applications.

In practice, pipelines often combine both patterns. For example:

- A company collects user activity data from multiple applications, websites, and mobile devices (fan-in).
- The processed data is stored in Delta Lake for historical analysis while real-time alerts trigger for unusual activity (fan-out).
