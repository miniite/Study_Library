---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/custom_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom logs

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/)

<!-- explainer:start -->
> **From Microsoft Learn** - Schematize log sources that no built-in Lakewatch parser covers by authoring custom YAML parsers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

Lakewatch schematizes ingested data with **parsers**: versioned YAML documents that describe the output columns of a log source. Lakewatch provides [built-in parsers](<supported_logs.md>) for common security sources. When you ingest a source that no built-in parser covers, or you want to tailor the columns, validators, or observables a parser produces, author a **custom parser**.

Custom and built-in parsers use the same YAML format and attach to datasources the same way. You can browse all parsers (built-in and custom) on the dedicated **Parsers** page in the Lakewatch navigation.

## In this section

| Topic | Description |
| --- | --- |
| [Create a custom parser](<create_a_custom_parser.md>) | Write, save, attach, and test a custom parser for a source no built-in parser covers |
| [Parser reference](<parser_reference/_index.md>) | The YAML parser format: field attributes, types, validators, observables, and classification |
