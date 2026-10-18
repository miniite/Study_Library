---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/parser_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parser reference

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for the YAML parser format used by parser-based security log ingestion in Lakewatch, including field attributes, types, validators, and observables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

A parser is a YAML document that describes the output columns of a security log source. A parser is versioned and stored in a Unity Catalog catalog and schema; editing a parser appends a new immutable version, so a datasource that pins a version is not affected by later edits. This page describes the parser syntax that Lakewatch accepts.

## Sections (read in order)

1. [Document structure + Event time](<01_Document_structure_Event_time.md>)
2. [Field attributes](<02_Field_attributes.md>)
3. [Supported types](<03_Supported_types.md>)
4. [Observables](<04_Observables.md>)
5. [Built-in and custom parsers](<05_Built_in_and_custom_parsers.md>)
6. [Versioning and deletion](<06_Versioning_and_deletion.md>)
