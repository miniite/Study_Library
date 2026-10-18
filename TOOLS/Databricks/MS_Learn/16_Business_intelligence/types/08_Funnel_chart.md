---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/08_Funnel_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Funnel chart

[← Counter visualization](<07_Counter_visualization.md>) · [Gantt chart →](<09_Gantt_chart.md>) · section 8/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The funnel chart helps analyze the change in a metric at different stages. To use the funnel, specify a `step` and a `value` column.

For example, the following funnel chart shows how users progress through stages of a signup flow. Each stage represents a step in the process, with its size reflecting the number of users who reached that step.

![Funnel example](<../../_media/funnel_9ce960_9fa77a.png>)

**Configuration values**: For this funnel chart, the following values were set:

- Dataset: User Engagement Funnel Stages
- Visualization: Funnel
- X axis: `stage`
- Y axis: `count`
  - Aggregation type: `SUM`
- Color column:
  - Dataset column: `count`

**SQL query**: The following SQL query generated the dataset for this funnel chart visualization.

```sql
SELECT *
FROM VALUES
  ('Visited Website', 10000),
  ('Signed Up', 4000),
  ('Activated Account', 2500),
  ('Added First Item', 1500),
  ('Completed Purchase', 800)
AS funnel(stage, count);
```
