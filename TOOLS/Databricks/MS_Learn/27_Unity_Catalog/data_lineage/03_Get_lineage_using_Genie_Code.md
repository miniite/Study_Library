---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_lineage/03_Get_lineage_using_Genie_Code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage in Unity Catalog - Get lineage using Genie Code

[← View lineage in Catalog Explorer](<02_View_lineage_in_Catalog_Explorer.md>) · [Permissions →](<04_Permissions.md>) · section 3/5 of [Lineage in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use Unity Catalog data lineage to perform impact analysis, investigate root causes, and track sensitive data flow across Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code can answer lineage questions in natural language.

To get lineage information using Genie Code:

1. In the workspace sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Browse or search for the catalog, click the catalog name, and then click the ![Genie code color icon.](<../../_media/sparklecoloricon_f8d86f_2c2b51.svg>) Genie Code icon in the upper-right corner.
3. At the Genie Code prompt, type:
   - `/getTableLineages` to view upstream and downstream dependencies.
   - `/getTableInsights` to access metadata-driven insights, such as user activity and query patterns.

These queries enable Genie Code to answer questions like "show me downstream lineages" or "who queries this table most often."



## Query lineage with system tables

You can use the lineage system tables to programmatically query lineage data. For detailed instructions, see [System tables reference](<../../25_Administration/system_tables/_index.md>) and [Lineage system tables reference](<../../25_Administration/lineage/_index.md>).

Note

Lineage for Unity Catalog UDFs is not available in the lineage system tables. See [View UDF lineage](#view-udf-lineage).
