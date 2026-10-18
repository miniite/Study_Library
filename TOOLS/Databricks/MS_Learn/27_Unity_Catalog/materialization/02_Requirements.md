---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/materialization/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialization for metric views - Requirements

[← How materialization works](<01_How_materialization_works.md>) · [Configuration reference →](<03_Configuration_reference.md>) · section 2/7 of [Materialization for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Accelerate metric view queries with materialization: pre-computed aggregations, automatic incremental updates, and aggregate-aware query rewrite.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use materialization for metric views:

- Your workspace must have serverless compute enabled to run Lakeflow pipelines.
- A SQL warehouse or compute resource running Databricks Runtime 17.3 or above. Metric views without materialization are supported starting with Databricks Runtime 16.4. For the minimum runtime for each feature, see [Metric view feature availability](<../feature_availability.md>).

Important

You can't materialize a metric view when the view or any of its source tables uses [row-level security (RLS)](<../filters_and_masks/_index.md>), [column masks](<../filters_and_masks/_index.md>), or [attribute-based access control (ABAC) policies](<../abac.md>). Because a materialization is pre-computed once using the owner's identity, serving it to other users would bypass the per-user access controls these features enforce at query time. For details, see [Query rewrite mode](#query-rewrite-mode).
