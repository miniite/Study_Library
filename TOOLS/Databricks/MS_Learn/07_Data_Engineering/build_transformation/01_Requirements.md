---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/build_transformation/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a visual data prep in Lakeflow Designer - Requirements

[← overview](<_index.md>) · [Add a data source →](<02_Add_a_data_source.md>) · section 1/8 of [Create a visual data prep in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Lakeflow Designer visual data prep: add a data source, chain operators on the canvas, preview results, write to Unity Catalog, and schedule as a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation](https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use Lakeflow Designer, you must have:

- A Azure Databricks workspace with Unity Catalog enabled.
- `CAN USE` permission on at least one general purpose compute resource (serverless or all-purpose).

Select which compute to use from the compute picker in the top right of Designer, next to the **Schedule** button.

## Create a new visual data prep

To create a new visual data prep, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New** in the sidebar and select **Visual data prep**.

Designer opens with a welcome screen where you can add a data source or explore a sample visual data prep.

To find your existing visual data prep files, open the **Visual data prep** page from the sidebar. This page lists all of your visual data prep files and includes a getting-started video to help you start using Lakeflow Designer.
