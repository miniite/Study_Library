---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/09_Gantt_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Gantt chart

[← Funnel chart](<08_Funnel_chart.md>) · [Heatmap chart →](<10_Heatmap_chart.md>) · section 9/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Gantt charts display data as horizontal bars on a continuous axis, encoding the start, end, and duration of each item at a glance. Use them to visualize project schedules, manufacturing workflows, and other events that span a range of time.

Each bar spans from a start value to an end value on the x-axis. The start and end fields must be the same type: date, datetime, or numeric.

![Gantt chart example](<../../_media/gantt_cd8fe1_d8a62d.png>)

**Configuration values**: The following Gantt chart example uses these values:

- Dataset: Project Tasks
- Visualization: Gantt
- Rows:
  - `Task`
  - `Subtask`
- Range:
  - Start: `MIN(StartTime)`
  - End: `MAX(EndTime)`
- Color:
  - Field: `FIRST(Status)`

**SQL query**: The following SQL query generates the dataset named `Project Tasks` for this Gantt chart visualization.

```sql
SELECT * FROM VALUES
  ('Build', 'API schema', DATE'2026-03-15', DATE'2026-03-29', 'Done'),
  ('Build', 'Auth migration', DATE'2026-04-05', DATE'2026-05-10', 'Blocked'),
  ('Build', 'Backend', DATE'2026-03-25', DATE'2026-04-20', 'Done'),
  ('Build', 'Frontend', DATE'2026-04-10', DATE'2026-05-05', 'In Progress'),
  ('Deploy', 'Monitoring', DATE'2026-06-15', DATE'2026-07-10', 'Planned'),
  ('Deploy', 'Prod rollout', DATE'2026-06-01', DATE'2026-06-25', 'Planned'),
  ('Deploy', 'Staging rollout', DATE'2026-05-20', DATE'2026-06-10', 'Planned'),
  ('Design', 'Hi-fi mockups', DATE'2026-03-10', DATE'2026-03-28', 'Done'),
  ('Design', 'User research', DATE'2026-03-01', DATE'2026-03-12', 'Done'),
  ('Design', 'Wireframes', DATE'2026-03-08', DATE'2026-03-22', 'Done'),
  ('Test', 'Integration', DATE'2026-04-20', DATE'2026-05-15', 'Planned'),
  ('Test', 'UAT', DATE'2026-05-01', DATE'2026-05-20', 'Planned'),
  ('Test', 'Unit tests', DATE'2026-04-15', DATE'2026-05-08', 'In Progress')
AS tasks(Task, Subtask, StartTime, EndTime, Status);
```
