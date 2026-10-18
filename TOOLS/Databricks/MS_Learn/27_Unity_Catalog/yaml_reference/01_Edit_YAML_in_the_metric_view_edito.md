---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/yaml_reference/01_Edit_YAML_in_the_metric_view_edito"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view YAML syntax reference - Edit YAML in the metric view editor + Top-level YAML fields

[← overview](<_index.md>) · [Source →](<02_Source.md>) · section 1/12 of [Metric view YAML syntax reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/12)** - Complete YAML syntax reference for metric view definitions: version, source, joins, fields, measures, filters, window measures, and materialization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/yaml-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Edit YAML in the metric view editor

You can write and edit the YAML described on this page directly in the metric view editor. In Catalog Explorer, open a metric view and click the `<>` button to edit the definition. To generate YAML from a natural language description instead, open Genie Code from the editor. For the full editor walkthrough, see [Create a metric view](<../create/_index.md>).

The YAML definition for a metric view includes the following top-level fields:

| Field | Type | Description |
| --- | --- | --- |
| `version` | String | Required. The version of the metric view YAML specification that the definition uses, such as `1.1`. This is the version of the specification format, not a revision number that you assign to your own definition. Use one of the supported specification versions. See [YAML specification versions](<../feature_availability.md#versions>). |
| `comment` | String | Optional. Description of the metric view. |
| `source` | String | Required. The source data for the metric view. Can be any table-like Unity Catalog asset including a metric view or a SQL query. See [Source](#source). |
| `parameters` | Array | Optional. Named values that callers pass when they query the metric view as a table-valued function. See [Parameters](#parameters). |
| `filter` | String | Optional. A SQL boolean expression that applies to all queries. See [Filter](#filter). |
| `joins` | Array | Optional. Star schema and snowflake schema joins. See [Joins](#joins). |
| `fields` | Array | Conditional. Field definitions including name, expression, and optional semantic metadata. Required if no `measures` are specified. See [Fields](#fields). The `dimensions` keyword is accepted as a synonym for backward compatibility. |
| `measures` | Array | Conditional. Measure definitions including name, aggregate expression, and optional semantic metadata. Required if no `fields` are specified. See [Measures](#measures). |
| `materialization` | Object | Optional. Configuration for accelerating queries with materialized views. Includes refresh schedule and materialized view definitions. See [Materialization](#materialization). |
