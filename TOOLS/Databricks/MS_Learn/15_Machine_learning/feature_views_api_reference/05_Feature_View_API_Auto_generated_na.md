---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/05_Feature_View_API_Auto_generated_na"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Feature View API - Auto-generated names

[← Feature View API - `delete_feature()`](<04_Feature_View_API_delete_feature.md>) · [Feature View API - Supported functions →](<06_Feature_View_API_Supported_functio.md>) · section 5/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When `name` is omitted, a name is automatically generated. Generated names follow the pattern: `{column}_{function}_{window}`. For example:

- `price_avg_rolling_1h` (1-hour average price)
- `transaction_count_rolling_30d_1d` (30-day count of transaction with 1d delay from event timestamp)
