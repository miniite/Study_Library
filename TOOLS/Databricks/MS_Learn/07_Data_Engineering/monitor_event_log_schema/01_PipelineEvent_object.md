---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/01_PipelineEvent_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - PipelineEvent object

[← overview](<_index.md>) · [The details object →](<02_The_details_object.md>) · section 1/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Represents a single pipeline event in the event log.

| Field | Description |
| --- | --- |
| `id` | A unique identifier for the event log record. |
| `sequence` | A JSON string containing metadata to identify and order events. |
| `origin` | A JSON string containing metadata for the origin of the event, for example, the cloud provider, the cloud provider region, user, and pipeline information. See [Origin object](#origin). |
| `timestamp` | The time the event was recorded, in UTC. |
| `message` | A human-readable message describing the event. |
| `level` | The warning level. The possible values are:   - `INFO`: Informational events - `WARN`: Unexpected, but non-critical issues - `ERROR`: Event failure that might need user attention - `METRICS`: Used for high-volume events stored only in the Delta table, and not shown in the pipelines UI. |
| `maturity_level` | The stability of the event schema. The possible values are:   - `STABLE`: The schema is stable and does not change. - `NULL`: The schema is stable and does not change. The value might be `NULL` if the record was created before the `maturity_level` field was added ([release 2022.37](https://learn.microsoft.com/en-us/azure/databricks/release-notes/dlt/2022/37/)). - `EVOLVING`: The schema is not stable and might change. - `DEPRECATED`: The schema is deprecated and the Lakeflow pipelines runtime might stop producing this event at any time.   It is not recommended to build monitoring or alerts based on `EVOLVING` or `DEPRECATED` fields. |
| `error` | If an error occurred, details describing the error. |
| `details` | A JSON string containing structured details of the event. This is the primary field used for analyzing events. The JSON string format depends on the `event_type`. See [The details object](#details) for more information. |
| `event_type` | The event type. For a list of event types, and what details object type they create, see [The details object](#details). |
