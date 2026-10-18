---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/maps/02_Region_lookup_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Map visualizations - Region lookup tables

[← Choropleth options](<01_Choropleth_options.md>) · [Point map options →](<03_Point_map_options.md>) · section 2/5 of [Map visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about map visualization configuration options for AI/BI dashboards
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Find the section that matches your **Region** setting and download its lookup table to check which names, abbreviations, or codes are supported.

### Administrative

| Level | Lookup table |
| --- | --- |
| Country | [country-names.csv](https://assets.docs.databricks.com/_extras/documents/country-names.csv) |
| State/Province | [state-province-names.csv](https://assets.docs.databricks.com/_extras/documents/state-province-names.csv) |
| County/City | [county-district-names.csv](https://assets.docs.databricks.com/_extras/documents/county-district-names.csv) |
| Town/Township | [town-names.csv](https://assets.docs.databricks.com/_extras/documents/town-names.csv) |
| City/Village | [city-village-names.csv](https://assets.docs.databricks.com/_extras/documents/city-village-names.csv) |

Note

For admin-0 (country) boundaries, you can use English names from the `name_en` column directly as the identifier in your query. For other region levels, use the `name_en` column to look up supported values, but use one of the other columns as the identifier in your query.

### Postal

ZIP or postal codes use [zipcode-codes.csv](https://assets.docs.databricks.com/_extras/documents/zipcode-codes.csv).

### CSA / CBSA

CSA (Combined Statistical Areas) groups adjacent metropolitan and micropolitan areas with economic ties. CBSA (Core Based Statistical Areas) covers individual metropolitan and micropolitan areas.

| Level | Lookup table |
| --- | --- |
| Combined Statistical Areas | [us-csa-codes.csv](https://assets.docs.databricks.com/_extras/documents/us-csa-codes.csv) |
| Core Based Statistical Areas | [us-cbsa-codes.csv](https://assets.docs.databricks.com/_extras/documents/us-cbsa-codes.csv) |

### Legislative

| Level | Lookup table |
| --- | --- |
| State senate districts | [senate-names.csv](https://assets.docs.databricks.com/_extras/documents/senate-names.csv) |
| Congressional districts | [congressional-district-codes.csv](https://assets.docs.databricks.com/_extras/documents/congressional-district-codes.csv) |

### NUTS

NUTS is the EU Nomenclature of Territorial Units for Statistics, with three levels: NUTS 1 (major socioeconomic regions), NUTS 2 (basic regions for regional policy), and NUTS 3 (small regions for specific diagnoses).

| Level | Lookup table |
| --- | --- |
| NUTS 1 | [eu-nuts-1-codes.csv](https://assets.docs.databricks.com/_extras/documents/eu-nuts-1-codes.csv) |
| NUTS 2 | [eu-nuts-2-codes.csv](https://assets.docs.databricks.com/_extras/documents/eu-nuts-2-codes.csv) |
| NUTS 3 | [eu-nuts-3-codes.csv](https://assets.docs.databricks.com/_extras/documents/eu-nuts-3-codes.csv) |
