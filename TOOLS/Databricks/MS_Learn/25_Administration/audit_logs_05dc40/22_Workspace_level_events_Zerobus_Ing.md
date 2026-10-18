---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/22_Workspace_level_events_Zerobus_Ing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Zerobus Ingest events

[← Workspace-level events - Ingestion events](<21_Workspace_level_events_Ingestion_e.md>) · [Workspace-level events - Data classification events →](<23_Workspace_level_events_Data_classi.md>) · section 22/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to streaming records into Delta tables with [Zerobus Ingest](https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-overview), across the gRPC, Arrow Flight, MQTT, and OpenTelemetry interfaces.

These events are logged under the `service_name` of `zerobus`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createEphemeralStream` | A user opens a Zerobus stream to write records to a Delta table over the gRPC interface. | - `tableName`: Fully qualified name (`catalog.schema.table`) of the target Unity Catalog table - `recordType`: Record serialization format for the stream (for example, `PROTO` or `JSON`) - `recordsCount`: Number of records ingested over the stream |
| `insertRecords` | A user writes records to a Delta table using the REST API interface. Successful inserts for the same table and stream are aggregated and logged periodically rather than per request. | - `tableName`: Fully qualified name (`catalog.schema.table`) of the target Unity Catalog table - `recordsCount`: Number of records ingested. A value of `-1` indicates the count could not be determined because the request failed before the request body was parsed. |
| `flightCreateStream` | A user opens a Zerobus stream to write records to a Unity Catalog table using [Arrow Flight](https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-arrow-flight). | - `tableName`: Fully qualified name (`catalog.schema.table`) of the target Delta table - `recordsCount`: Number of records ingested over the stream |
| `ingestOtelRecords` | A user ingests [OpenTelemetry](https://learn.microsoft.com/en-us/azure/databricks/ingestion/opentelemetry/) records into a Delta table. Successful ingests for the same table, stream, and record type are aggregated and logged periodically rather than per request. | - `tableName`: Fully qualified name (`catalog.schema.table`) of the target Unity Catalog table - `recordsCount`: Number of records ingested - `recordType`: OpenTelemetry signal type for the records (for example, `trace`, `metrics`, or `logs`) |
