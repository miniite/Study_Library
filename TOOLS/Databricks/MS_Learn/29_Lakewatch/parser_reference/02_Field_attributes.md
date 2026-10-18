---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/parser_reference/02_Field_attributes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parser reference - Field attributes

[← Document structure + Event time](<01_Document_structure_Event_time.md>) · [Supported types →](<03_Supported_types.md>) · section 2/6 of [Parser reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Reference for the YAML parser format used by parser-based security log ingestion in Lakewatch, including field attributes, types, validators, and observables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Attribute | Applies to | Description |
| --- | --- | --- |
| `name` | All fields | Output column name. Also the default source key, unless `path` is set. |
| `type` | All fields | Output column type. See [Supported types](#supported-types). |
| `required` | All fields | If `true`, the field must be present for an event to match this parser. Defaults to `false`. |
| `path` | All fields | Source location to read the value from, when it differs from `name`, such as `published` or `actor.id`. |
| `comment` | All fields | Description of the field, surfaced to help you write detection rules. |
| `time_formats` | `TIMESTAMP` types | List of formats to parse the timestamp with. See [Timestamps](#timestamps). |
| `validate` | `STRING` | A single validator. See [Validators](#validators). |
| `observables` | `STRING` | One or more observable types to extract. See [Observables](#observables). |
| `scan_for_observables` | `VARIANT` | Key-matching rules for extracting observables from nested content. See [Scan for observables](#scan-for-observables). |
| `fields` | `VARIANT` | Nested field definitions. |
| `element` | `ARRAY` | The element definition of the array. |
