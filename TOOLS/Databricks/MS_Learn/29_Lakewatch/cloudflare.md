---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/cloudflare"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/cloudflare"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cloudflare audit logs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/cloudflare)

<!-- explainer:start -->
> **From Microsoft Learn** - Ingest Cloudflare audit logs into Lakewatch from cloud storage and schematize them with the built-in cloudflare\_audit parser.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/cloudflare](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/cloudflare); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

## Overview

Cloudflare audit logs record the history of changes made within your Cloudflare account, including account-level actions such as logins and zone configuration changes. Lakewatch ingests Cloudflare audit logs from cloud storage using Auto Loader and schematizes the data with the built-in `cloudflare_audit` parser. This is a cloud storage source, not an API connector.

## Onboard Cloudflare audit logs

To ingest Cloudflare audit logs, create a cloud-storage datasource for it and attach the built-in **`cloudflare_audit`** parser so events are written to a schematized parsed table. For prerequisites, Unity Catalog access, and the full datasource setup steps, see [Cloud storage](<cloud_storage/_index.md>).

## Parsed schema and observables

The built-in `cloudflare_audit` parser schematizes Cloudflare audit logs into a parsed table. Every parsed table also carries the Lakewatch-managed columns:

- `lw_id`: A non-null string Lakewatch uses as the primary key, supporting deduplication across incremental reads.
- `time`: A non-null event timestamp assigned by the parser.
- `lw_meta`: Standard Lakewatch processing metadata.
- `lw_observables`: Values extracted from fields marked as security observables in the parser.

For more information, see the [Parser reference](<parser_reference/_index.md>).

Parsed table schema

The `cloudflare_audit` parser writes the following columns (generated from the parser definition):

| Column | Data type |
| --- | --- |
| `ActionResult` | `BOOLEAN` |
| `ActionType` | `STRING` |
| `ActorEmail` | `STRING` |
| `ActorID` | `STRING` |
| `ActorIP` | `STRING` |
| `ActorType` | `STRING` |
| `ID` | `STRING` |
| `Interface` | `STRING` |
| `Metadata` | `VARIANT` |
| `NewValue` | `VARIANT` |
| `OldValue` | `VARIANT` |
| `OwnerID` | `STRING` |
| `ResourceID` | `STRING` |
| `ResourceType` | `STRING` |
| `time` | `TIMESTAMP` |

Parser observables

The parser extracts the following fields into `lw_observables` (generated from the parser definition):

| Field | Observable |
| --- | --- |
| `ActorEmail` | `email` |
| `ActorID` | `actor_id` |
| `ActorID` | `username` |
| `ActorIP` | `ip` |
| `OwnerID` | `actor_id` |
| `OwnerID` | `username` |
