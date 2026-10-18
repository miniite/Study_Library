---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/agent_metadata/02_Synonyms"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent metadata in metric views - Synonyms

[← What is agent metadata?](<01_What_is_agent_metadata.md>) · [Format specifications →](<03_Format_specifications.md>) · section 2/4 of [Agent metadata in metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use semantic metadata in metric views to enhance data visualization and improve LLM accuracy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Synonyms help LLM tools, such as [Genie](<../../11_Genie/genie_agents.md>), discover fields (also called dimensions) and measures through user input by providing alternative names. You can define synonyms using either block style or flow style YAML. Each field or measure can have up to 10 synonyms. Each synonym is limited to 255 characters.

The following example shows synonyms defined on the `order_date` field (when orders were placed) and `total_revenue` measure (sum of all order prices). The synonyms allow users to ask questions using natural language such as "show me revenue by order time" or "what are total sales by date of order":

```yaml
version: 1.1
source: samples.tpch.orders

fields:
  - name: order_date
    expr: o_orderdate
    # block style
    synonyms:
      - 'order time'
      - 'date of order'

measures:
  - name: total_revenue
    expr: SUM(o_totalprice)
    # flow style
    synonyms: ['revenue', 'total sales']
```
