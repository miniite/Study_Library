---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/parser_reference/06_Versioning_and_deletion"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parser reference - Versioning and deletion

[← Built-in and custom parsers](<05_Built_in_and_custom_parsers.md>) · [overview ↑](<_index.md>) · section 6/6 of [Parser reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Reference for the YAML parser format used by parser-based security log ingestion in Lakewatch, including field attributes, types, validators, and observables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Editing a parser appends a new immutable version. Existing versions are never changed, and version numbers are never reused. The server assigns each new version the next number in sequence. Only the parser's owner can add a version.

A datasource pins a specific version, so it keeps using that version until you explicitly change it. See [Change a parser's version](<../datasources/04_Edit_datasource_settings.md#change-parsers-on-a-datasource>).

You can delete a whole custom parser, which removes all of its versions. There is no operation to delete an individual version. Only the owner can delete a parser, and deletion is blocked while any datasource references any version of the parser. Before deleting, detach the parser from every datasource that uses it (change each datasource to a different parser and save the change) then delete the parser.

## Limits

A parser document is at most 256 KB.
