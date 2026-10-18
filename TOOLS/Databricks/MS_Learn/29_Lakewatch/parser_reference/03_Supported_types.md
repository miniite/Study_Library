---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/parser_reference/03_Supported_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parser reference - Supported types

[← Field attributes](<02_Field_attributes.md>) · [Observables →](<04_Observables.md>) · section 3/6 of [Parser reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Reference for the YAML parser format used by parser-based security log ingestion in Lakewatch, including field attributes, types, validators, and observables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`STRING`, `BOOLEAN`, `TINYINT` (`BYTE`), `SMALLINT` (`SHORT`), `INT` (`INTEGER`), `BIGINT` (`LONG`), `FLOAT` (`REAL`), `DOUBLE`, `DECIMAL(p,s)`, `TIMESTAMP`, `TIMESTAMP_LTZ`, `TIMESTAMP_NTZ`, `DATE`, `BINARY`, `VARIANT`, `STRUCT`, and `ARRAY`.

Only the types listed above are supported. To model nested objects, use `VARIANT` with inner `fields`. A `VARIANT` tolerates additional, undeclared fields without breaking the parser.

### Choosing between STRUCT and VARIANT

`STRUCT` and `VARIANT` both model nested data, but they make opposite trade-offs. A `STRUCT` declares the shape up front: you list its members and their types, and the parsed column holds exactly what you declare. A `VARIANT` keeps the raw, semi-structured value whole, and you read into it by path at query time, for example with `try_variant_get`. You can still declare `fields` under a `VARIANT`, but that only attaches validation and observables to those paths; it doesn't drop the rest of the value.

Use `STRUCT` when you know the shape and want a stable, typed contract:

- The shape lives in the parser spec, so it's versioned and reviewed. Queries, detections, and dashboards read each member as a known type and don't break when the source data shifts.
- Reads are cheaper. A `STRUCT` is a real typed column that you access with dot notation and that Spark can prune, whereas a `VARIANT` is decoded on every read.
- The cost is rigidity: anything you don't declare is dropped, and you must update the parser when the shape changes.

Use `VARIANT` when the shape is unknown, evolving, or too large to model field by field:

- It keeps up with schema changes on its own. Sources such as AWS CloudTrail and Okta add fields with no parser change.
- It handles mixed or conflicting shapes, such as a path that's an object in one event and a string in another, which a single `STRUCT` type can't represent.
- It preserves the original payload for later reprocessing, and lets you land data first and model it later.
- It scales to payloads with hundreds of fields without declaring each one.
- The cost is that you get no typing or validation at ingest, and you pay to extract fields on every query. A common pattern is to promote the few fields you query most into typed fields.

## Timestamps

A `TIMESTAMP` field is parsed with the formats listed in `time_formats`, tried in order, using [`parse_timestamp`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/parse_timestamp). Each entry is either a predefined format keyword or a literal Spark datetime pattern:

| Entry | Meaning |
| --- | --- |
| `#rfc3339` | The RFC 3339 family. |
| `#iso8601`, `#common`, `#extended` | Other predefined format keywords. |
| `#unix` | A numeric Unix timestamp, in seconds. Millisecond values aren't detected. |
| `MM/dd/yyyy hh:mm:ss a` | A literal pattern. |

List the formats the log actually uses so that parsing is not overly permissive.

## Validators

A validator asserts a condition on a `STRING` field. Use exactly one of the following:

| Validator | True when |
| --- | --- |
| `in: [...]` | The value is one of the listed strings. |
| `not_in: [...]` | The value is not one of the listed strings. |
| `contains_any: [...]` | The value contains at least one listed substring. |
| `contains_none: [...]` | The value contains none of the listed substrings. |
