---
id: "TOOLS/Databricks/MS_Learn/18_Compute/flexible_node_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve compute launch reliability using flexible node types

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types)

<!-- explainer:start -->
> **From Microsoft Learn** - Use flexible node types to improve classic compute launch reliability and reduce compute costs through intelligent instance type fallback.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types](https://learn.microsoft.com/en-us/azure/databricks/compute/flexible-node-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Classic compute resources in Azure Databricks use flexible node types, which allows your compute resource to fall back to alternative, compatible instance types when your specified instance type is unavailable.

This behavior improves compute launch reliability by reducing capacity failures (stockout errors) during compute launches. For spot instances with fallback, flexible node types can attempt to acquire instances multiple times across different instance types before falling back to on-demand instances. This results in a higher percentage of instances running as spot instead of on-demand, reducing your total compute costs.

## Sections (read in order)

1. [How flexible node types works + Enable flexible node types in your workspace](<01_How_flexible_node_types_works_Enab.md>)
2. [Specify a custom fallback list](<02_Specify_a_custom_fallback_list.md>)
3. [View the acquired instance types](<03_View_the_acquired_instance_types.md>)
4. [Frequently asked questions](<04_Frequently_asked_questions.md>)
