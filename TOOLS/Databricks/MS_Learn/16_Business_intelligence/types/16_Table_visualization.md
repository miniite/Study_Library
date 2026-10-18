---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/16_Table_visualization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Table visualization

[← Scatter visualization](<15_Scatter_visualization.md>) · [Waterfall chart →](<17_Waterfall_chart.md>) · section 16/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The table visualization shows data in a standard table but allows you to manually reorder, hide, and format the data.

Note

Tables can display up to 64K rows or 10MB.

![Table example](<../../_media/table_633c7f_da5032.png>)

**Configuration values**: For this table visualization example, the following values were set:

- Dataset: samples.tpch.lineitem
- Visualization: Table
- Title: `Line item summary by supplier`
- Columns:
  - Display row number: Enabled
  - Field: `l_orderkey`
  - Field: `l_extendedprice`
    - Format: Custom
    - Type: `$` (Currency)
  - Field: `l_discount`
    - Format: Custom
    - Type: `%` (Percent)
  - Field: `l_tax`
    - Format: Custom
    - Type: `%` (Percent)
  - Field: `l_shipdate`
  - Field: `l_shipmode`
- Filter
  - Field: `TPCH lineitem.l_supplierkey`

**Configuration options**: For table visualization configuration options, see [Table and pivot table visualizations](<../tables/_index.md>).

**SQL query**: For this table visualization, the following SQL query was used to generate the dataset named `TPCH lineitem`.

```sql
SELECT * FROM samples.tpch.lineitem
```
