---
id: "TOOLS/Databricks/MS_Learn/18_Compute/single_user_fgac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-grained access control on dedicated compute

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how serverless compute provides data filtering with dedicated compute, enabling users to use dedicated compute to query tables that use row filters and column masks, dynamic views, materialized views, and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac](https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Fine-grained access control allows you to restrict access to specific data using views, row filters, and column masks. This page explains how serverless compute is used to enforce fine-grained access controls on dedicated compute resources.

Note

Dedicated compute is all-purpose or jobs compute configured with **Dedicated** access mode (formerly single user access mode). See [Access modes](<../configure/_index.md>).

## Sections (read in order)

1. [Requirements + How data filtering works on dedicated compute](<01_Requirements_How_data_filtering_wo.md>)
2. [View query performance when data filtering is engaged](<02_View_query_performance_when_data_f.md>)
3. [Limitations](<03_Limitations.md>)
