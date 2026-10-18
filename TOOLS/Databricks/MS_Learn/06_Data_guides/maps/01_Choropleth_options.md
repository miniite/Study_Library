---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/maps/01_Choropleth_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/maps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Map options - Choropleth options

[← overview](<_index.md>) · [Marker options →](<02_Marker_options.md>) · section 1/3 of [Map options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about map visualization configuration options in Azure Databricks notebooks and Databricks SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/maps](https://learn.microsoft.com/en-us/azure/databricks/visualizations/maps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section covers the options for choropleth visualizations.

### General

To configure general options, click **General** and configure each of the following required settings:

- **Map**: Which geographic map to use. One of **Countries**, **USA**, or **Japan/Prefectures**. The results in the key column must appear in the map you choose.
- **Geographic column**: The column containing the locations for the map.
- **Geographic type**: The format of values in the key column. One of **Abbreviated name**, **Short name**, **Full name**, **ISO code (2 letters)**, **ISO code (3 letters)**, **ISO code (3 digits)**:

  | Format | Value |
  | --- | --- |
  | Abbreviated name | U.S.A, Brazil |
  | Short name | United States, Brazil |
  | Full name | United States, Brazil |
  | ISO code (2 letters) | US, BR |
  | ISO code (3 letters) | USA, BRA |
  | ISO code (numeric) | 840, 076 |

  If a geographic column value doesn't match one of the target field formats, no data is shown for that locality.

  For more information on supported map values and their corresponding abbreviated values, see [Supported map values](#supported-map-values).
- **Value Column**: Aggregates the result per key column.

### Colors

- **Clustering mode**: How data is segmented into steps along the color gradient.
  - **Equidistant** (default): Results are segmented into the number of segments you specify in the **Steps** field, and each segment's range is the same size.
  - **Quantile**: Results are segmented into a number of segments less than or equal to the value you specify in the **Steps** field, where each segment contains the same number of results, regardless of the segment's numeric range.
  - **K-mean**: Results are segmented into the number of segments you specify in the **Steps** field, and the results in each segment are clustered near a common mean.
- **Steps**: The number of colors to use inclusive of **Min Color** and **Max Color** in the map and the legend. If **Clustering Mode** is **Quantile**, there may be fewer steps than you specify here.
- **Min Color**: The color for the lowest value range.
- **Max Color**: The color for the highest value range.
- **No Value Color**: The color for locations with no result in the query. Often, this color is outside of the gradient range between **Min Color** and **Max Color**.
- **Background Color**: The color for the map background.
- **Border Color**: The color for borders between locations.

### Format

- **Value format**: Optionally override the automatically detected format for the value column.
- **Value placeholder**: An optional value to display for locations with no results. Defaults to **N/A**.
- **Show legend**: Uncheck to disable the legend.
- **Legend position**: Where in the visualization to display the legend.
- **Legend text alignment**: How to align text in the legend.
- **Show tooltip**: Whether to display a tooltip when you hover your cursor over a location.
- **Tooltip template**: An optional value to override the template used for tooltips.
- **Show popup**: Whether to display a popup when you click a location.
- **Popup template**: An optional value to override the template used for popups.

### Bounds

You can configure coordinates for the four corners of the area to show only a portion of the map. Set the coordinates manually, zoom in or out, or use the rectangular selector.
