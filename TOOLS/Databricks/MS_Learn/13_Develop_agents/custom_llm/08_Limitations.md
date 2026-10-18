---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_llm/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Custom LLM to create an AI agent for text (legacy) - Limitations

[← Use PDFs in Custom LLM](<07_Use_PDFs_in_Custom_LLM.md>) · [overview ↑](<_index.md>) · section 8/8 of [Use Custom LLM to create an AI agent for text (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to create a specialized LLM for custom text generation using Custom LLM.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Databricks recommends at least 100 inputs (either 100 rows in your Unity Catalog table or 100 manually-provided samples) to optimize your agent. When you add more inputs, the knowledge base that the agent can learn from increases, which improves agent quality and its response accuracy.
- If you provide a Unity Catalog table, the table name cannot contain any special characters (such as `-`).
- Only the following data types are supported as inputs: `string`, `int`, and `double`.
- Usage capacity is currently limited to 100k input and output tokens per minute.
- Workspaces that have [Enhanced Security and Compliance](<../../26_Security_compliance/privacy.md#esc>) enabled are not supported.
- Optimization may fail in workspaces that have [serverless egress control network policies with restricted access mode](<../../26_Security_compliance/network_policies.md>) or workspaces that have enabled [firewall support for workspace storage account](<../../26_Security_compliance/firewall_support/_index.md>).
