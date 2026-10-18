---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/advanced_techniques/05_Window_measures_Include_or_exclude"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced techniques for metric views - Window measures - Include or exclude the anchor row

[← Window measures - How `offset` shifts the window frame](<04_Window_measures_How_offset_shifts.md>) · [Window measures - Trailing, moving, or leading window measure example →](<06_Window_measures_Trailing_moving_or.md>) · section 5/14 of [Advanced techniques for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/14)** - Build window measures for time-series calculations and compose measures from other measures in Unity Catalog metric views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

See [Metric view feature availability](<../feature_availability.md>) for minimum compute and YAML specification version requirements.

For `trailing` and `leading` ranges, the optional `inclusive` or `exclusive` keyword controls whether the anchor row's window value (for example, today) is part of the rolling window:

| Keyword | Meaning | Anchor row in range? |
| --- | --- | --- |
| `inclusive` | *n* units **including** the anchor row. | Yes |
| `exclusive` (default) | *n* units **not including** the anchor row. | No |

The following example shows how `inclusive` and `exclusive` affect the rolling window for the anchor date `2025-01-05` with `trailing 3 day`.

Assume the underlying data has one row per day with the following values:

| Date | Value |
| --- | --- |
| `2025-01-02` | `1` |
| `2025-01-03` | `4` |
| `2025-01-04` | `2` |
| `2025-01-05` (anchor) | `5` |

Each modifier selects three days of rows relative to the anchor and sums their values:

| Modifier | Dates in window | Values | Sum |
| --- | --- | --- | --- |
| `trailing 3 day inclusive` | `01-03`, `01-04`, `01-05` | `4 + 2 + 5` | `11` |
| `trailing 3 day exclusive` | `01-02`, `01-03`, `01-04` | `1 + 4 + 2` | `7` |

`leading` ranges follow the same logic in the opposite direction.
