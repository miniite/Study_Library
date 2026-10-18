---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/what_is_cdc/03_What_is_a_snapshot"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture and snapshots - What is a snapshot?

[← What is a CDC feed?](<02_What_is_a_CDC_feed.md>) · [Automatically process CDC feeds →](<04_Automatically_process_CDC_feeds.md>) · section 3/7 of [Change data capture and snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Understand change data capture (CDC), snapshots, and slowly changing dimensions (SCD Type 1 and Type 2), and how to process each in Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A snapshot represents the complete state of a table at a specific point in time. Unlike CDC feeds that capture only changes, snapshots contain every row in the source table.

Teams do not always enable CDC feeds on operational databases for various reasons:

- Cost (CDC can increase load on production databases)
- Performance concerns on the source database
- Legacy systems that don't support CDC
- Organizational constraints (the teams managing ingestion don't own the upstream databases)

When a change feed is unavailable, snapshot-based ingestion is the only option. Snapshots can come from:

- Periodic exports from relational databases (Oracle, Postgres, SQL Server)
- Cloud storage file dumps from upstream systems
- Delta tables (each table version is effectively a snapshot)
- OpenSharing from upstream tenants

Because snapshots don't capture record-level changes, identifying what changed requires comparing records across snapshots to infer inserts, updates, and deletes.
