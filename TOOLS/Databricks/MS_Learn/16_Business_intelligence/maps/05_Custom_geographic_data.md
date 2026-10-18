---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/maps/05_Custom_geographic_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Map visualizations - Custom geographic data

[← Path map options](<04_Path_map_options.md>) · [overview ↑](<_index.md>) · section 5/5 of [Map visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about map visualization configuration options for AI/BI dashboards
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can render maps directly from a [GEOMETRY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type) or [GEOGRAPHY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geography-type) column in any dataset. Use this to visualize custom shapes such as sales territories, school districts, and store catchment areas, or to plot points without splitting coordinates into separate latitude and longitude columns.

The map draws each row independently, so shapes or points can overlap if your data has multiple rows per region. To combine rows into a single shape per region, use a geometry measure in a metric view. See [Limitations](#limitations) and [Local metric views](<../local_metric_views.md>).

### Define a metric view with a geometry measure

In your metric view YAML, set the geometry or geography column as a measure using one of the supported aggregations: `ST_UNION_AGG`, `ST_ENVELOPE_AGG`, `FIRST`, or `LAST`. Use dimensions for the non-geometry columns you want to group by.

The following local metric view defines `region` as a dimension, `total_sales` as a numeric measure, and uses `ST_UNION_AGG` to combine per-row boundaries into a single shape per region:

```yaml
version: 0.1
source: sales.territories

dimensions:
  - name: region
    expr: region

measures:
  - name: total_sales
    expr: SUM(sales_amount)
  - name: region_shape
    expr: ST_UNION_AGG(boundary)
```

If your geographic data is stored as a serialized string or binary value, cast it to `GEOMETRY` or `GEOGRAPHY` in the measure expression.

### Create a choropleth map

Choropleth maps support `Polygon` and `MultiPolygon` shapes.

1. Add the metric view as a dataset.
2. Set the visualization type to **Choropleth map**.
3. Under **Region**, select **Custom geometry** and select your geometry measure (for example, `region_shape`).
4. Under **Color**, select a numeric measure such as `total_sales`.

### Create a point map

Point maps support `Point` and `MultiPoint` shapes. Use a `Point`-valued geometry measure such as `FIRST(location)` or `ST_UNION_AGG(location)`.

1. Add the metric view as a dataset.
2. Set the visualization type to **Point map**.
3. Under **Coordinates**, select **Geometry** and select your geometry measure.
4. Optional: Under **Size**, select a numeric measure to vary point sizes.

### Create a path map

Path maps support `LineString` and `MultiLineString` shapes. Use a `LineString`-valued geometry measure, or combine per-row segments into a single path per group with `ST_UNION_AGG`.

1. Add the metric view as a dataset.
2. Set the visualization type to **Path map**.
3. Under **Path**, select your geometry measure.
4. Optional: Under **Color**, select a field to color the lines.

### Limitations

Custom geographic data has the following limitations:

- `GROUP BY` isn't supported on `GEOMETRY` or `GEOGRAPHY` columns. To combine multiple rows into a single shape per group, aggregate geometry as a metric view measure using `ST_UNION_AGG`, `ST_ENVELOPE_AGG`, `FIRST`, or `LAST`. Otherwise, each row is rendered independently and shapes may overlap.
- The map renderer uses WGS84 (`SRID 4326`). Databricks reprojects `GEOMETRY` columns in other SRIDs automatically; `GEOGRAPHY` columns must already be `SRID 4326`. Use [ST\_Transform](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/st_transform) in your measure expression to reproject if needed.
- `GEOMETRY` columns with `SRID 0` (unknown coordinate system) aren't rendered.
- `GeometryCollection` values and columns that mix multiple shape types aren't supported.
- Label encodings aren't supported on maps that use a geometry or geography column.
