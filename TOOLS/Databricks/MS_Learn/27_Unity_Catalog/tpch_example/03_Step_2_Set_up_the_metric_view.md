---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tpch_example/03_Step_2_Set_up_the_metric_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: build a metric view with joins and data modeling - Step 2: Set up the metric view

[← Step 1: Create the metric view and open the editor](<02_Step_1_Create_the_metric_view_and.md>) · [Step 3: Define the source and joins →](<04_Step_3_Define_the_source_and_joins.md>) · section 3/9 of [Tutorial: build a metric view with joins and data modeling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Build a sales analytics metric view on the TPC-H dataset with snowflake joins, transformed fields, and composable, filtered, and window measures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set a version and a description for the metric view. The `version` determines the YAML specification version, and the `comment` documents the metric view's purpose, which appears in Catalog Explorer. Azure Databricks manages the version for you.

### Catalog Explorer UI

The version is defined for you. To add or edit the description after you save the metric view:

1. In Catalog Explorer, search for the metric view and click its name.
2. Click **Description**, then enter a description of the metric view. You can use the sample description shown in the **YAML editor** tab.

This text corresponds to the `comment` field in the YAML definition. For more ways to edit a metric view, see [Edit a metric view](<../manage.md#edit>).

### YAML editor

```yaml
version: 1.1

comment: |-
  Sales analytics metric view for order performance analysis.
  Joins orders with customers and geography.
  Owner: Analytics Team
  Last updated: 2025-01-15
```
