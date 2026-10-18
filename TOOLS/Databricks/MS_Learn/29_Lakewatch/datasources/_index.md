---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/datasources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage datasources

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/)

<!-- explainer:start -->
> **From Microsoft Learn** - A datasource is a configured pipeline that ingests raw security data and applies parsers to write schematized, governed tables. Create, configure, and manage datasources in the Lakewatch UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

This page explains the components of a datasource and teaches you how to create and manage datasources in the UI. A datasource is a configured pipeline that ingests raw security data and writes it to schematized, governed Unity Catalog tables ready for security analysis. A datasource combines an **ingestion method** with one or more **parsers**.

## Sections (read in order)

1. [Ingestion methods](<01_Ingestion_methods.md>)
2. [Parsers](<02_Parsers.md>)
3. [Manage existing datasources](<03_Manage_existing_datasources.md>)
4. [Edit datasource settings](<04_Edit_datasource_settings.md>)
