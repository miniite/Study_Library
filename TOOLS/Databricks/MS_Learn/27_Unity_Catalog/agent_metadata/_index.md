---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/agent_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent metadata in metric views

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use semantic metadata in metric views to enhance data visualization and improve LLM accuracy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/agent-metadata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent metadata (also known as semantic metadata) enhances data visualization and improves large language model (LLM) accuracy by providing display names, format specifications, and synonyms that give business context to your metrics. This metadata helps visualization tools and natural language tools like [Genie Agents](<../../11_Genie/genie_agents.md>) interpret and work with your data more effectively.

Note

Requires Databricks Runtime 17.3 and YAML version 1.1. See [version requirements](<../feature_availability.md#versions>).

## Sections (read in order)

1. [What is agent metadata?](<01_What_is_agent_metadata.md>)
2. [Synonyms](<02_Synonyms.md>)
3. [Format specifications](<03_Format_specifications.md>)
4. [Complete example](<04_Complete_example.md>)
