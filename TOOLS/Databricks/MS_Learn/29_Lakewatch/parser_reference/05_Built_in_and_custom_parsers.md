---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/parser_reference/05_Built_in_and_custom_parsers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parser reference - Built-in and custom parsers

[← Observables](<04_Observables.md>) · [Versioning and deletion →](<06_Versioning_and_deletion.md>) · section 5/6 of [Parser reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Reference for the YAML parser format used by parser-based security log ingestion in Lakewatch, including field attributes, types, validators, and observables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakewatch provides **built-in parsers** for common security log sources, and lets you author **custom parsers** for sources that aren't covered or that you want to tailor. Both use the YAML format described above.

### Discover and inspect built-in parsers

When you [attach parsers to a datasource](<../datasources/02_Parsers.md#parsers>), you can browse the available built-in parsers and select the ones that match your source. Inspect a built-in parser to see the columns it produces (its fields, types, validators, and observables) before you attach it, so you can confirm it matches the events you're ingesting.

Built-in parsers are read-only. To customize one, use the **Clone** action on the parser to create an editable custom parser seeded from the built-in parser's definition, then adjust and save it. Cloning is a UI convenience that copies the definition into a new custom parser (version 1). It isn't a server-side clone operation, and the built-in parser itself is unchanged.

### Author a custom parser

To create a custom parser, provide a YAML document in the format described above and save it to a Unity Catalog catalog and schema. Creating a parser stores the definition as version 1 and records you as the parser's owner.

Define your fields carefully, because an event that matches no parser is routed to a dead-letter sentinel rather than failing the pipeline. An event whose values don't convert to the declared types, or that fails a validator, won't match the parser.
