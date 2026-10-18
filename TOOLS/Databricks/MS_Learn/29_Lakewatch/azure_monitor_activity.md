---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/azure_monitor_activity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/azure-monitor-activity"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Monitor activity logs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/azure-monitor-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - Ingest Azure Monitor activity logs into Lakewatch from cloud storage and schematize them with the built-in azure\_monitor\_activity parser.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/azure-monitor-activity](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/azure-monitor-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

## Overview

The Azure Monitor activity log records subscription-level events across your Azure resources, including resource operations and service health events. Lakewatch ingests Azure Monitor activity logs from cloud storage using Auto Loader and schematizes the data with the built-in `azure_monitor_activity` parser. This is a cloud storage source, not an API connector.

## Onboard Azure Monitor activity logs

To ingest Azure Monitor activity logs, create a cloud-storage datasource for it and attach the built-in **`azure_monitor_activity`** parser so events are written to a schematized parsed table. For prerequisites, Unity Catalog access, and the full datasource setup steps, see [Cloud storage](<cloud_storage/_index.md>).

## Parsed schema and observables

The built-in `azure_monitor_activity` parser schematizes Azure Monitor activity logs into a parsed table. Every parsed table also carries the Lakewatch-managed columns:

- `lw_id`: A non-null string Lakewatch uses as the primary key, supporting deduplication across incremental reads.
- `time`: A non-null event timestamp assigned by the parser.
- `lw_meta`: Standard Lakewatch processing metadata.
- `lw_observables`: Values extracted from fields marked as security observables in the parser.

For more information, see the [Parser reference](<parser_reference/_index.md>).

Parsed table schema

The `azure_monitor_activity` parser writes the following columns (generated from the parser definition):

| Column | Data type |
| --- | --- |
| `time` | `TIMESTAMP` |
| `resourceId` | `STRING` |
| `tenantId` | `STRING` |
| `operationName` | `STRING` |
| `operationVersion` | `STRING` |
| `category` | `STRING` |
| `resultType` | `STRING` |
| `resultSignature` | `STRING` |
| `resultDescription` | `STRING` |
| `durationMs` | `BIGINT` |
| `callerIpAddress` | `STRING` |
| `correlationId` | `STRING` |
| `identity` | `VARIANT` |
| `level` | `STRING` |
| `location` | `STRING` |
| `properties` | `VARIANT` |
| `roleLocation` | `STRING` |
| `providerGuid` | `STRING` |
| `providerName` | `STRING` |

Parser observables

The parser extracts the following fields into `lw_observables` (generated from the parser definition):

| Field | Observable |
| --- | --- |
| `callerIpAddress` | `ip` |
| `correlationId` | `trace_id` |

The following `VARIANT` fields are scanned for observables by matching nested key names; the observable types extracted from each:

| Field | Observable types scanned |
| --- | --- |
| `identity` | `ip`, `username` |
| `properties` | `ip`, `username` |
