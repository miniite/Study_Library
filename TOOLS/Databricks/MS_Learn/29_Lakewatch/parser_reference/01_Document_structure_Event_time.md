---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/parser_reference/01_Document_structure_Event_time"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parser reference - Document structure + Event time

[← overview](<_index.md>) · [Field attributes →](<02_Field_attributes.md>) · section 1/6 of [Parser reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Reference for the YAML parser format used by parser-based security log ingestion in Lakewatch, including field attributes, types, validators, and observables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Document structure

```yaml
description: Product audit events # what this log source is
fields:
  - name: event_name
    type: STRING
    required: true
    validate:
      in: ['sale', 'buy']
  - name: source_ip
    type: STRING
    observables: [ip]
  - name: actor
    type: VARIANT
    fields:
      - name: id
        type: STRING
        observables: [actor_id]
time:
  coalesce:
    - path: published
      time_formats: ['#rfc3339']
```

You can provide `description` in the YAML as shown here, or set it in the UI when you create the parser (recommended).

Every parser produces a `time` column: the event timestamp Lakewatch clusters on. You must define it with a top-level `time` block rather than a field in `fields`; a custom parser without one is rejected. Because Lakewatch always produces the `time` column and it's always a `TIMESTAMP`, you don't set its `name`, `type`, or `required`. Don't add a `time` field to `fields`: the name is reserved for the column that the top-level `time` block produces, and a parser that declares it as a field is rejected.

The top-level `time` block takes a `coalesce` list: a prioritized list of sources that Lakewatch evaluates in order, using the first non-null value. If every source is null, Lakewatch falls back to the ingestion time and sets `lw_meta.missing_timestamp` to `true`. Each source is one of the following:

- **Path**: read the value from a source location:

  ```yaml
  time:
    coalesce:
      - path: published
        time_formats: ['#rfc3339']
  ```
- **Path with a regular expression**: extract the value from a source location with a regex:

  ```yaml
  time:
    coalesce:
      - path: raw_message
        regexp: '<pattern>'
        match_group_index: 1 # which capture group holds the value; defaults to 1
        time_formats: ['#unix']
  ```

`time_formats` uses the same format sets and patterns as a `TIMESTAMP` field. See [Timestamps](#timestamps).

Because `time` isn't a field, it isn't used in [classification](#classification). To require the source event-time field to be present for an event to match, add it as a `required` field in `fields`.
