---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_calculations/08_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are custom calculations? - Examples

[← Use parameters in custom calculations](<07_Use_parameters_in_custom_calculati.md>) · [overview ↑](<_index.md>) · section 8/8 of [What are custom calculations?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to create and use custom calculations with AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following examples demonstrate common uses for custom calculations. Each custom calculation appears in the dataset's schema on the data tab. On the canvas, you can choose the custom calculation as a field.

### Conditionally filter and aggregate data

Use a `CASE` statement to conditionally aggregate data. The following example uses the `samples.nyctaxi.trips` dataset and calculates the sum of fares for all rides that start in the 10103 zip code.

```sql
SUM(CASE
  WHEN pickup_zip=10103 THEN fare_amount
  WHEN pickup_zip!=10103 THEN 0
END)
```

### Construct strings

Use the `CONCAT` function to construct a new string value. See [`concat` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/concat) and [`concat_ws` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/concat_ws).

```sql
CONCAT(first_name, ' ', last_name)
```

### Format dates

Use `DATE_FORMAT` to format date strings that appear in visualizations.

```sql
DATE_FORMAT(tpep_pickup_datetime, 'YYYY-MM-dd')
```
