---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data Classification - Requirements

[← overview](<_index.md>) · [Use data classification →](<02_Use_data_classification.md>) · section 1/6 of [Data Classification](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to automatically classify and tag sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Your workspace must have [serverless compute](<../../18_Compute/serverless.md>) available (enabled by default in workspaces with Unity Catalog).
- To enable data classification, you must own the catalog or have the `MANAGE` privilege on it.
- To enable automatic tagging for a catalog, you must have `USE CATALOG` on the catalog, `APPLY TAG` on the catalog, and `ASSIGN` on the tag being applied.
- To view classification results in the UI, you must have either:
  - `MANAGE` on the catalog, or
  - `READ METADATA` on the catalog, or
  - `USE CATALOG`, `USE SCHEMA`, and `SELECT` on the catalog.
- To see sample values associated with detections, you must have `SELECT` on the [The results system table](#results-system-table).

Note

By default, only account admins have `MANAGE` and `ASSIGN` permissions on data classification system governed tags. Account admins can grant `MANAGE` and `ASSIGN` for individual governed tags to other users, service principals, or groups. See [Manage permissions on governed tags](<../manage_permissions.md>).
