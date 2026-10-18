---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/api_ingestion/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest data from an API in pipelines - Prerequisites

[← overview](<_index.md>) · [Pattern 1: Periodic pulls as a materialized view →](<02_Pattern_1_Periodic_pulls_as_a_mate.md>) · section 1/4 of [Ingest data from an API in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Ingest data from an HTTP or REST API into Lakeflow pipelines using a materialized view, the Python Data Source API, or a scheduled job with Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion](https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A pipeline. To create one, see [Lakeflow pipelines tutorials](<../tutorials.md>).
- API credentials, such as a token or key, stored as a Azure Databricks secret. Never hardcode credentials in pipeline source code. See [Secret management](<../../26_Security_compliance/secrets/_index.md>).
- Network access from your pipeline compute to the API endpoint.
- Familiarity with streaming tables and materialized views, the dataset types these patterns produce. See [Streaming tables](<../streaming_tables.md>) and [Materialized views](<../materialized_views.md>).

## Choose a pattern

There's no native generic REST-API source in pipelines, so when you pull from an arbitrary API, pick one of three patterns based on data volume and how often you ingest:

| Pattern | Use when |
| --- | --- |
| [Periodic pulls as a materialized view](#pattern-periodic-pulls) | Payloads are small to medium and pulled once per pipeline run, such as reference data, daily FX rates, or a paginated but boundable API. |
| [Python Data Source API](#pattern-data-source-api) | You need to poll a high-volume or streaming API incrementally, with checkpointed progress so a restart doesn't re-read everything. |
| [Decoupled ingestion with Auto Loader](#pattern-decoupled-autoloader) | You want to isolate API-specific quirks from your transformation logic and get exactly-once file tracking for free. |
