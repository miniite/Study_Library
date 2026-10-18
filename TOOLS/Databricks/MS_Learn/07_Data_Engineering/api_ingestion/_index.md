---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/api_ingestion"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest data from an API in pipelines

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion)

<!-- explainer:start -->
> **From Microsoft Learn** - Ingest data from an HTTP or REST API into Lakeflow pipelines using a materialized view, the Python Data Source API, or a scheduled job with Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion](https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Ingesting from an API means pulling data over HTTP from a web service, usually as paginated JSON, rather than reading from a file or a database. Unlike files or a message bus, there's no built-in generic API source, so you handle authentication, pagination, and rate limits yourself. Lakeflow pipelines support three patterns for ingesting from an arbitrary API. Which one fits depends on your volume and refresh needs.

Important

Before you write any custom API-ingestion code, check whether a managed connector already exists for your source. Lakeflow Connect ships built-in connectors for many common software as a service (SaaS) APIs, such as Salesforce, Workday, ServiceNow, and Google Analytics, and there's a growing set of partner connectors as well. If a connector covers your source, it handles authentication, pagination, and incremental extraction for you, and it's almost always less work than a hand-rolled ingestion. See [Lakeflow Connect connector concepts](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/). Use the patterns below only when no connector fits.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Pattern 1: Periodic pulls as a materialized view](<02_Pattern_1_Periodic_pulls_as_a_mate.md>)
3. [Pattern 2: High-volume or streaming APIs with the Python Data Source API](<03_Pattern_2_High_volume_or_streaming.md>)
4. [Pattern 3: Decouple ingestion with a scheduled job and Auto Loader](<04_Pattern_3_Decouple_ingestion_with.md>)
