---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_visualizations/02_Inherit_the_dashboard_theme"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom visualizations in AI/BI dashboards - Inherit the dashboard theme

[← Create a custom visualization](<01_Create_a_custom_visualization.md>) · [Filter other widgets on selection →](<03_Filter_other_widgets_on_selection.md>) · section 2/10 of [Custom visualizations in AI/BI dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Use custom visualizations to build Vega-Lite charts in AI/BI dashboards, including gauge, radar, bullet, sunburst, and radial charts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Custom visualizations automatically adapt to the dashboard's theme, including light and dark mode. The following chart elements inherit theme values without any changes to your specification:

- Axis, legend, title, and header fonts match the dashboard's configured fonts.
- Axis grid lines match the dashboard's gridline color for the active mode.
- The chart background is transparent over the widget's themed background.

Settings you define in your specification's `config` block take precedence over the inherited defaults.

### Reference theme values in expressions

To style marks with theme-aware values, reference the following signals inside a Vega-Lite expression (`{ "expr": "..." }`):

| Signal | Description |
| --- | --- |
| `colors` | Pre-resolved color tokens for the active mode. Use these for common values such as `colors.textPrimary.default`, `colors.gridColor`, and `colors.markHighlightColor`. Do not index these with `[mode]`; they are already resolved. |
| `mode` | The active color mode, either `'light'` or `'dark'`. Use it to index `dashboardTheme` fields that provide per-mode variants. |
| `dashboardTheme` | The full theme configured by the dashboard owner, including fonts (`resolvedFontSettings`), the categorical palette (`visualizationColors`), and per-mode colors (`gridLineColor`). Fields with per-mode variants require the `[mode]` index. |

The `colors` and `dashboardTheme` signals are independent. The `colors` signal provides convenience tokens resolved for the active mode, while `dashboardTheme` exposes the complete owner-configured theme. Use `colors` first, and use `dashboardTheme` for fonts, the full palette, or any value `colors` doesn't provide.

The following examples demonstrate how to reference theme values:

- Use the dashboard's body font for a text mark:

  ```json
  { "expr": "dashboardTheme.resolvedFontSettings.fieldValue.fontFamily" }
  ```
- Use the dashboard's title color for the active mode:

  ```json
  { "expr": "dashboardTheme.resolvedFontSettings.fieldTitle.fontColor[mode]" }
  ```
- Use a color from the dashboard's categorical palette:

  ```json
  { "expr": "dashboardTheme.visualizationColors[0]" }
  ```

Note

The `colors` tokens are already resolved for the active mode. Skip the `[mode]` index and use `colors.markHighlightColor`, not `colors.markHighlightColor[mode]`. Fields under `dashboardTheme` that have per-mode variants, such as `dashboardTheme.gridLineColor[mode]`, require the `[mode]` index.
