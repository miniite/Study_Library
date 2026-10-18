---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/agent_metadata/01_What_is_agent_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent metadata in metric views - What is agent metadata?

[← overview](<_index.md>) · [Synonyms →](<02_Synonyms.md>) · section 1/4 of [Agent metadata in metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use semantic metadata in metric views to enhance data visualization and improve LLM accuracy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent metadata includes display names, format specifications, and synonyms that provide additional context. This metadata helps visualization tools, such as AI/BI dashboards, and natural language tools, such as [Genie Agents](<../../11_Genie/genie_agents.md>), interpret and work with your data more effectively. Agent metadata is defined in the metric view YAML definition.

Note

When you create or alter metric views with specification version 1.1, any single-line comments (denoted with `#`) in the YAML definition are removed when the definition is saved. See [Upgrade to YAML 1.1](<../yaml_reference/_index.md>) for options and recommendations when upgrading existing YAML definitions.

The examples on this page use the TPC-H sample dataset (`samples.tpch.orders`), which is available by default in [Unity Catalog datasets](<../../06_Data_guides/databricks_datasets.md#uc-datasets>). The TPC-H dataset models a wholesale supply chain with tables for orders, customers, suppliers, and parts. Column names in the `orders` table use the `o_` prefix (for example, `o_orderdate` for order date, `o_totalprice` for total price). For details about the TPC-H schema and data model, see [Tutorial: build a metric view with joins and data modeling](<../tpch_example/_index.md>).

## Display names

Display names provide human-readable labels that appear in visualization tools instead of technical column names. Display names are limited to 255 characters.

The following example shows display names defined on the `order_date` field (tracking when orders were placed) and `total_revenue` measure (calculating the sum of all order prices).

```yaml
version: 1.1
source: samples.tpch.orders

fields:
  - name: order_date
    expr: o_orderdate
    display_name: 'Order Date'

measures:
  - name: total_revenue
    expr: SUM(o_totalprice)
    display_name: 'Total Revenue'
```
