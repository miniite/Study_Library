---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/maps/03_Point_map_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Map visualizations - Point map options

[← Region lookup tables](<02_Region_lookup_tables.md>) · [Path map options →](<04_Path_map_options.md>) · section 3/5 of [Map visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about map visualization configuration options for AI/BI dashboards
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A point map places a marker at a set of coordinates for each row in your data.

### Configure a point map

In the **Data** tab, click **+ Add SQL dataset**, paste the following query, and run it:

Sample dataset

```sql
SELECT city, latitude, longitude, population
FROM VALUES
  ('New York',     40.7128,  -74.0060, 8336817),
  ('Los Angeles',  34.0522, -118.2437, 3979576),
  ('Chicago',      41.8781,  -87.6298, 2693976),
  ('Houston',      29.7604,  -95.3698, 2320268),
  ('Phoenix',      33.4484, -112.0740, 1608139),
  ('Philadelphia', 39.9526,  -75.1652, 1603797),
  ('San Antonio',  29.4241,  -98.4936, 1434625),
  ('San Diego',    32.7157, -117.1611, 1386932),
  ('Dallas',       32.7767,  -96.7970, 1304379),
  ('San Jose',     37.3382, -121.8863, 1013240)
AS t(city, latitude, longitude, population);
```

In the visualization editor, configure the following:

1. Under **Coordinates**, select **Longitude/Latitude**.
   1. Under **Longitude**, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) and select `longitude`.
   2. Under **Latitude**, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) and select `latitude`.
2. Under **Size**, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) and select `population`.

![Point map example showing US cities sized by population.](<../../_media/point_map_example_b00938_49cc59.png>)

### Coordinates

Use the visualization editor to configure the **Coordinates**:

- **Longitude/Latitude**: Choose the column that contains the **Longitude** and **Latitude** components of the map coordinates.
- **Geometry**: Select a [GEOMETRY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type) or [GEOGRAPHY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geography-type) column to use as the point location instead of separate latitude and longitude columns. See [Custom geographic data](#custom-geographic-data).

### Color

For ungrouped data, click the color swatch to change the point colors shown on the map. To apply a grouping strategy, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) in the **Color** section of the visualization editor. You can adjust the automatically assigned colors by clicking the color swatch next to each group label in the editor.

### Size

Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) in the **Size** section to choose a field that reflects quantity. This lets you display dots of varying sizes based on the data value.
