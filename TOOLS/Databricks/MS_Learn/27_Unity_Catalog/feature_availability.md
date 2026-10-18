---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/feature_availability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/feature-availability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metric view feature availability

**Learn page** · `feature-availability` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/feature-availability)

<!-- explainer:start -->
> **From Microsoft Learn** - Minimum Databricks Runtime and YAML specification version requirements for metric view features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/feature-availability](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/feature-availability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metric views were introduced in Databricks Runtime 16.4. The following table lists minimum Databricks Runtime version requirements for specific features added in later versions.

Note

You can also work with metric views on a SQL warehouse. A SQL warehouse is automatically updated with the latest Databricks SQL compute version, so you don't manage runtime versions the way you do for a cluster. See [Channels](https://learn.microsoft.com/en-us/azure/databricks/sql/release-notes/#channel).

| Databricks Runtime version | Features |
| --- | --- |
| 19 | - [Numeric `offset` and `range` on a consecutive integer index column](<advanced_techniques/_index.md>) (YAML specification 1.1) - [Derived column names](<yaml_reference/_index.md>) |
| 18.2 | - [Parameters](<yaml_reference/03_Parameters.md#parameters>) - [Wildcard expressions for fields and measures](<yaml_reference/_index.md>) (YAML specification 1.1) |
| 18.1 | - [One-to-many joins](<joins/03_Join_cardinality.md#join-cardinality>) (YAML specification 1.1) - [Window measure `offset` modifier](<advanced_techniques/_index.md>) (YAML specification 1.1) - [`inclusive` and `exclusive` modifiers on `trailing` and `leading` window ranges](<advanced_techniques/_index.md>) (YAML specification 1.1) - [Join optimization with `rely.at_most_one_match`](<yaml_reference/_index.md>) |
| 18.0 | - [BI compatibility mode](<../24_Technology_partners/bi_metric_view/_index.md>) - [`REFRESH MATERIALIZED VIEW`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-refresh-full) |
| 17.3 | - [Snowflake schema](<joins/_index.md>) - [Agent metadata](<agent_metadata/_index.md>): comments, synonyms, formatting, display names (YAML specification 1.1) - [`TEMPORARY` metric views](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-view) - [Materialization](<materialization/_index.md>) - [JDBC/ODBC support through Thrift server](<../23_Developers/metadata.md>) |

## YAML specification versions

The metric view YAML specification is versioned independently of Databricks Runtime. The following sections describe what each version adds.

### Version 1.1

Adds support for agent metadata (display names, formatting, synonyms) and the optional `comment` field for metric views, fields (also called dimensions), and measures. See [Agent metadata in metric views](<agent_metadata/_index.md>).

Also adds the following fields and modifiers (require Databricks Runtime 18.1 or above):

- The `cardinality` field on joins, including the `one_to_many` value. See [Join cardinality](<joins/03_Join_cardinality.md#join-cardinality>).
- The `offset` field on window specifications. See [How `offset` shifts the window frame](<advanced_techniques/_index.md>).
- The `inclusive` and `exclusive` modifiers on `trailing` and `leading` range values. See [Include or exclude the anchor row](<advanced_techniques/_index.md>).
- Unitless numeric `offset` and `range` on a consecutive integer index column (requires Databricks Runtime 19 or above). See [Window measures on a numeric index column](<advanced_techniques/_index.md>).

### Version 0.1

Initial release of the metric view YAML specification.
