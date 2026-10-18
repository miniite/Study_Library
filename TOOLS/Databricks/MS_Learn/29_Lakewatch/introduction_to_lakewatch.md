---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/introduction_to_lakewatch"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/introduction-to-lakewatch/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Introduction to Lakewatch

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/introduction-to-lakewatch/)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakewatch is a Databricks feature that brings security information and event management (SIEM) capabilities directly into your lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/introduction-to-lakewatch/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/introduction-to-lakewatch/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

Lakewatch is a Databricks feature that brings security information and event management (SIEM) capabilities directly into your lakehouse. It helps security teams detect threats, investigate incidents, and respond to security events.

## What does Lakewatch do?

Lakewatch gives security teams a single place to:

- **Ingest security data** from sources like CrowdStrike, Okta, AWS CloudTrail, and more, using managed connectors, cloud storage paths, or existing tables in your workspace.
- **Schematize data** into governed tables with a consistent set of standard fields, using parsers, so you can write detection rules and queries that work across different sources of data.
- **Detect threats** with SQL-based detection rules that run on a schedule.
- **Investigate incidents** through alerts that automatically group related signals, track entity risk scores, and link to the events and entities involved.
- **Query security data** with SQL directly in the Lakewatch UI, with support for time-range filtering, no-code refinements, and detailed row inspection.
- **Investigate with AI** using Genie, a context-aware AI assistant that helps you write queries, build detection rules, and investigate threats using natural language.

## How it works

Lakewatch uses [datasources](<datasources/_index.md>) to bring security data into your workspace. A datasource combines an **ingestion method** (how raw data is read) with one or more **parsers** that schematize the raw data into governed Unity Catalog tables:

- **Raw data**: Unprocessed data read from external sources by the datasource's ingestion method.
- **Parsed tables**: Schematized tables written by the datasource's [parsers](<parser_reference/_index.md>). Each parser describes the output columns of a log source and adds the Lakewatch-managed `lw_id`, `lw_meta`, and [`lw_observables`](<parser_reference/04_Observables.md#observables>) columns.

Parsed data is ready for security analysis:

- [**Detection rules**](<detections.md>) run SQL queries against your parsed tables on a schedule. When a rule's conditions match, it generates a [**signal**](<signals.md>): a record of what was detected, when it happened, and which entities were involved.
- Lakewatch automatically correlates related signals into [**alerts**](<alerts.md>) for investigation. Analysts can assign, classify, and track alerts through resolution, and [export them](<alert_destinations.md>) to Jira, ServiceNow, or Tines.
- The [**query page**](<queries.md>) lets you run SQL queries across your security data for ad hoc investigation, with support for time-range filtering, no-code refinements, and detailed row inspection.

Lakewatch also monitors its own pipelines and generates [system events](<system_events.md>) when it detects processing problems or configuration errors. These are tracked in separate system errors.

## The Overview page

When you open Lakewatch, you land on the **Overview** page, your homepage. It summarizes ingestion, detection, and alert activity across your workspace, and gives you a fast path into [Genie](<genie/_index.md>) for natural-language investigation. In a new workspace, the panels start empty and populate as you create [datasources](<datasources/_index.md>) and [detection rules](<detections.md>), and as detections generate [alerts](<alerts.md>).

## Additional resources

- [End-to-end walkthrough](<quickstart_guide.md>): Walk through the core Lakewatch workflow.
- [Ingest data](<datasources/_index.md>): Create and manage datasources.
