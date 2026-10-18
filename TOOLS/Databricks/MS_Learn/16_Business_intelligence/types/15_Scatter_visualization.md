---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/15_Scatter_visualization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Scatter visualization

[← Sankey diagram](<14_Sankey_diagram.md>) · [Table visualization →](<16_Table_visualization.md>) · section 15/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scatter visualizations are commonly used to show the relationship between two numerical variables. You can encode the third dimension with color to show how the numerical variables differ across groups.

![Scatter example](<../../_media/scatter_ef9703_a4eee7.png>)

**Configuration values**: For this scatter visualization example, the following values were set:

- Dataset: samples.tpch.lineitem
- Visualization: Scatter
- Title: `Total price and quantity by ship mode and supplier`
- X-axis:
  - Field: `l_quantity`
  - Display name: `Quantity`
  - Scale type: `Continuous`
  - Transform: `None`
- Y-axis:
  - Field: `l_extendedprice`
  - Scale type: `Continuous`
  - Transform: `None`
  - Display name: `Price`
- Color:
  - Field: `l_shipmode`
  - Legend title: `Ship mode`
- Filter
  - Field: `TPCH lineitem.l_supplierkey`

**SQL query**: For this scatter visualization, the following SQL query was used to generate the dataset named `TPCH lineitem`.

```sql
SELECT * FROM samples.tpch.lineitem
```
