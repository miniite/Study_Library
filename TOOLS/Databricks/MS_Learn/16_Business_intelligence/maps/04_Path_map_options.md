---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/maps/04_Path_map_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Map visualizations - Path map options

[← Point map options](<03_Point_map_options.md>) · [Custom geographic data →](<05_Custom_geographic_data.md>) · section 4/5 of [Map visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about map visualization configuration options for AI/BI dashboards
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A path map draws lines on the map. Each line comes from a geometry column, with one line per row, or from a sequence of points that are connected in order.

### Configure a path map

In the **Data** tab, click **+ Add SQL dataset**, paste the following query, and run it:

Sample dataset

```sql
SELECT line_name, line_type, ST_GEOMFROMTEXT(wkt, 4326) AS route
FROM VALUES
  ('Line 1 Yonge-University', 'Subway',     'LINESTRING(-79.4103 43.7804, -79.4065 43.7442, -79.3985 43.7057, -79.3860 43.6709, -79.3826 43.6612, -79.3790 43.6524, -79.3807 43.6453, -79.3868 43.6509, -79.3884 43.6549, -79.3934 43.6672, -79.3998 43.6681, -79.4041 43.6674, -79.4160 43.6840, -79.4353 43.6987, -79.4473 43.7247, -79.4617 43.7497, -79.4936 43.7647, -79.5022 43.7740, -79.5273 43.7942)'),
  ('Line 2 Bloor-Danforth',  'Subway',     'LINESTRING(-79.5357 43.6375, -79.5115 43.6482, -79.4843 43.6497, -79.4595 43.6558, -79.4526 43.6570, -79.4263 43.6622, -79.4111 43.6659, -79.3998 43.6681, -79.3860 43.6709, -79.3585 43.6767, -79.3450 43.6801, -79.3126 43.6866, -79.3016 43.6890, -79.2886 43.6952, -79.2795 43.7113, -79.2635 43.7325)'),
  ('Line 4 Sheppard',        'Subway',     'LINESTRING(-79.4106 43.7615, -79.3866 43.7669, -79.3762 43.7691, -79.3661 43.7714, -79.3462 43.7757)'),
  ('Line 5 Eglinton',        'Light rail', 'LINESTRING(-79.4880 43.6835, -79.4770 43.6900, -79.4650 43.6930, -79.4540 43.6952, -79.4420 43.6975, -79.4353 43.6987, -79.4190 43.7015, -79.4090 43.7035, -79.3985 43.7057, -79.3830 43.7085, -79.3660 43.7112, -79.3470 43.7150, -79.3250 43.7180, -79.3050 43.7220, -79.2850 43.7270, -79.2635 43.7325)'),
  ('Line 6 Finch West',      'Light rail', 'LINESTRING(-79.4936 43.7647, -79.5170 43.7638, -79.5330 43.7628, -79.5500 43.7580, -79.5680 43.7500, -79.5850 43.7410, -79.6030 43.7285)')
AS lines(line_name, line_type, wkt);
```

In the visualization editor, configure the following:

1. Set the visualization type to **Path map**.
2. Under **Path**, leave the source type set to **Geometry**. Next to **Geometry**, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) and select `route`.
3. Under **Color**, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) and select `line_name`.
4. Under **Pattern**, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) and select `line_type`.



### Path source

Under **Path**, select the source type that matches how your data defines each line:

- **Geometry**: Select a [GEOMETRY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type) or [GEOGRAPHY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geography-type) column of `LineString` or `MultiLineString` values. Each row is drawn as one line. Use this source for stored lines such as routes, transit lines, rivers, or borders. See [Custom geographic data](#custom-geographic-data).
- **Long/Lat sequence**: Draw a line by connecting a sequence of points from separate longitude and latitude columns. Set **Longitude** and **Latitude** to the coordinate columns, and set **Order** to the column that sequences the points. See [Order](#path-map-order).
- **Geometry point sequence**: Draw a line by connecting a sequence of points from a single `Point` [GEOMETRY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type) or [GEOGRAPHY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geography-type) column. Set **Point geometry** to the column, and set **Order** to the column that sequences the points. Only `Point` values are drawn; other geometry types are ignored.

The **Long/Lat sequence** and **Geometry point sequence** sources connect multiple rows into a line. Rows are grouped into one line for each combination of the categorical fields you bind, such as **Color** or **Pattern**, the same way a line chart groups its data. There's no separate path identifier field.

### Order

For the **Long/Lat sequence** and **Geometry point sequence** sources, set **Order** to the column that determines the sequence of points within each line, such as a timestamp or a step number. Points are connected in ascending order. The **Order** field doesn't apply to the **Geometry** source.

### Color

For ungrouped data, click the color swatch to change the line color shown on the map. To color lines by a field, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) in the **Color** section and select a field. You can adjust the automatically assigned colors by clicking the color swatch next to each group label in the editor.

### Size

Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) in the **Size** section to choose a numeric field that varies line thickness based on the data value. Varying line thickness by field is available only for the **Geometry** path source. Lines from the **Long/Lat sequence** and **Geometry point sequence** sources use a constant width.

### Pattern

Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) in the **Pattern** section to choose a categorical field that varies the dash style of each line.
