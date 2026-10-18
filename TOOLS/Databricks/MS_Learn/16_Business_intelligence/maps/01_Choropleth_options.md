---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/maps/01_Choropleth_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Map visualizations - Choropleth options

[← overview](<_index.md>) · [Region lookup tables →](<02_Region_lookup_tables.md>) · section 1/5 of [Map visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about map visualization configuration options for AI/BI dashboards
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A choropleth map colors geographic regions — such as countries, states, or counties — based on a numeric value in your data.

### Configure a choropleth map

In the **Data** tab, click **+ Add SQL dataset**, paste the following query, and run it:

Sample dataset

```sql
SELECT state, total_sales
FROM VALUES
  ('California', 98750),
  ('Texas', 87200),
  ('New York', 76300),
  ('Florida', 65100),
  ('Illinois', 54800),
  ('Pennsylvania', 48200),
  ('Ohio', 43500),
  ('Georgia', 41200),
  ('North Carolina', 39700),
  ('Michigan', 36100),
  ('New Jersey', 34800),
  ('Virginia', 32500),
  ('Washington', 31200),
  ('Arizona', 29700),
  ('Massachusetts', 28400),
  ('Tennessee', 26900),
  ('Indiana', 25100),
  ('Missouri', 23800),
  ('Maryland', 22600),
  ('Wisconsin', 21300),
  ('Minnesota', 20100),
  ('Colorado', 19400),
  ('Alabama', 18200),
  ('South Carolina', 17600),
  ('Louisiana', 16900),
  ('Kentucky', 15800),
  ('Oregon', 14700),
  ('Oklahoma', 13600),
  ('Connecticut', 12500),
  ('Utah', 11900),
  ('Iowa', 11200),
  ('Nevada', 10800),
  ('Arkansas', 10100),
  ('Mississippi', 9600),
  ('Kansas', 9200),
  ('New Mexico', 8700),
  ('Nebraska', 8300),
  ('West Virginia', 7900),
  ('Idaho', 7400),
  ('Hawaii', 7100),
  ('New Hampshire', 6800),
  ('Maine', 6400),
  ('Montana', 6100),
  ('Rhode Island', 5800),
  ('Delaware', 5400),
  ('South Dakota', 5100),
  ('North Dakota', 4800),
  ('Alaska', 4500),
  ('Vermont', 4200),
  ('Wyoming', 3900)
AS t(state, total_sales);
```

In the visualization editor, configure the following:

1. Set the visualization type to **Choropleth map**.
2. In the **Region** section, under **Country**, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>). Under **Values**, click **Select a country** and select **United States**.
3. In the **Region** section, under **State/Province**, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>). Under **Fields**, select `state`.
4. Under **Color**, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>), select `total_sales`, and set the transform to **SUM**.

![Choropleth map example showing total sales by US state.](<../../_media/choropleth_example_d9998d_f95281.png>)

### Region

The **Region** setting tells the map how to interpret the location values in your data. Choose the format that matches your data. Databricks supports administrative boundaries, postal codes, US Census statistical areas (CSA and CBSA), US legislative districts, and EU NUTS regions. For the levels available under each format, along with the names, abbreviations, or codes they accept, see [Region lookup tables](#region-lookup-tables).

If a value in your location column doesn't match the selected format, no data is shown for that region.

Alternatively, select **Custom geometry** to render region boundaries directly from a [GEOMETRY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type) or [GEOGRAPHY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geography-type) column in your data. See [Custom geographic data](#custom-geographic-data).

### Color

Colors populate automatically for each region that has data. Click the color swatch to choose a different color.

![The color setting section in the visualization editor shows the selected color and a plus sign with more options.](<../../_media/color_setting_63a3e1_4dc973.png>)

To color regions by a numeric field, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) in the **Color** section and select a field. You can apply a transformation such as `SUM` or `MEDIAN`. The map applies a color gradient across the range of values. To customize the colors, gradient, and labels, click the color swatch.
