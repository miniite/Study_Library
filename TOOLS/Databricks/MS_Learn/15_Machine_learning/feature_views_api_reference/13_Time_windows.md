---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/13_Time_windows"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Time windows

[← Training and inference API](<12_Training_and_inference_API.md>) · [Time windows - Time window timing →](<14_Time_windows_Time_window_timing.md>) · section 13/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Feature Views support four window types to control lookback behavior for time window-based aggregations. The window types available depend on the feature's source: streaming-source features can use rolling and sawtooth windows, and batch-source features can use rolling, tumbling, and sliding windows.

- Rolling windows look back from the event time. Duration and delay are explicitly defined.
- Tumbling windows are fixed, non-overlapping time windows. Each data point belongs to exactly one window.
- Sliding windows are overlapping, rolling time windows with a configurable slide interval.
- Sawtooth windows keep a long lookback window fresh over a streaming source using a hybrid batch and streaming path. See [Sawtooth window](#sawtooth-window).

The following illustration shows the tumbling, sliding, rolling, and sawtooth window types.

![Tumbling, sliding, rolling, and sawtooth lookback windows.](<../../_media/time_windows_overview_5fdbcd_fd38ed.png>)
