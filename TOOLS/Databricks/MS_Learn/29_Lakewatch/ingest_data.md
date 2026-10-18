---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/ingest_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest and parse

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakewatch ingests security data from cloud storage, existing tables, or API connectors and transforms it with parsers into schematized, governed Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

Lakewatch ingests security data from cloud storage, existing tables within Databricks, or API connectors. It then uses parsers to transform the data into a normalized schema ready for security analysis. This ingestion and parsing pipeline is called a datasource.

This section teaches you how to create and manage datasources, how to work with the built-in parsers provided for many common sources of security data, and how to create custom parsers.

## In this section

| Topic | Description |
| --- | --- |
| [Create and manage datasources](<datasources/_index.md>) | Choose an ingestion method, configure settings, attach parsers, and monitor health |
| [Supported logs](<supported_logs.md>) | Browse the log sources Lakewatch supports, with onboarding steps, parsed schema, and observables for each |
| [Custom logs](<custom_logs.md>) | Edit existing parsers or create custom parsers |
