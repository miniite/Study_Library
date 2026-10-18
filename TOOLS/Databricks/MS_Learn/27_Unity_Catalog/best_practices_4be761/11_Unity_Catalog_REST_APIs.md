---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/11_Unity_Catalog_REST_APIs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - Unity Catalog REST APIs

[← Cross-region and cross-platform sharing](<10_Cross_region_and_cross_platform_sh.md>) · [overview ↑](<_index.md>) · section 11/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you call Unity Catalog REST APIs directly, follow the general [REST API guidance](<../../23_Developers/rest_api/_index.md>) so that your integrations stay fast and reliable as your metastore grows:

- Paginate LIST calls. Unity Catalog LIST APIs, such as list tables, list schemas, and list catalogs, return results in pages. Set `max_results=0` and loop on the `next_page_token` in each response until no token is returned.
- Handle rate limits. Retry HTTP `429` responses with exponential backoff and jitter.
- Trim response fields. When you list tables to retrieve only their names, set `omit_properties=true` and `omit_columns=true` to return smaller responses faster.

The [Databricks SDKs](<../../23_Developers/sdks.md>) and [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) paginate automatically, so you only need to implement these patterns when you call the REST API directly.
