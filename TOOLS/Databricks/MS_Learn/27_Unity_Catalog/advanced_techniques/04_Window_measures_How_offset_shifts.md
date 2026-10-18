---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/advanced_techniques/04_Window_measures_How_offset_shifts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced techniques for metric views - Window measures - How `offset` shifts the window frame

[← Window measures - Define a window measure](<03_Window_measures_Define_a_window_me.md>) · [Window measures - Include or exclude the anchor row →](<05_Window_measures_Include_or_exclude.md>) · section 4/14 of [Advanced techniques for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/14)** - Build window measures for time-series calculations and compose measures from other measures in Unity Catalog metric views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

See [Metric view feature availability](<../feature_availability.md>) for minimum compute and YAML specification version requirements.

The `range` field defines the shape of the window relative to the anchor row, and `offset` slides that frame by the specified interval along `order`. The following table shows the frame for each `range` value with and without an `offset` of `k`, relative to the anchor row `t`:

| range | Frame without offset | Frame with `offset: k` |
| --- | --- | --- |
| `current` | `[t, t]` | `[t + k, t + k]` |
| `cumulative` | `(-infinity, t]` | `(-infinity, t + k]` |
| `trailing N` | `[t - N, t)` | `[t + k - N, t + k)` |
| `leading N` | `(t, t + N]` | `(t + k, t + k + N]` |
| `all` | entire partition | entire partition (unchanged) |

`offset` is independent of `semiadditive`. The `first` or `last` choice still controls how the measure collapses when `order` is not in the query's `GROUP BY`.

For best results, match `offset` to the natural grain of `order`. For monthly data, `offset: -12 month` is preferred over `offset: -365 day` because month and year arithmetic respects variable-length months and leap years, while `day` arithmetic does not.
