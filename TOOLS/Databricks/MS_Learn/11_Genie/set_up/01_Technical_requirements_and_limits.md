---
id: "TOOLS/Databricks/MS_Learn/11_Genie/set_up/01_Technical_requirements_and_limits"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage a Genie Agent - Technical requirements and limits

[← overview](<_index.md>) · [Required permissions →](<02_Required_permissions.md>) · section 1/9 of [Create and manage a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Create, share, and manage a Genie Agent in Azure Databricks. Each agent supports up to 50 Unity Catalog tables, views, or metric views and 200,000 conversations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following requirements and limits apply when using Genie Agents:

- **Unity Catalog:** The data for the Genie Agent must be registered to Unity Catalog. You can add up to 50 tables, views, or metric views to a Genie Agent.
- **Compute:** Genie Agents require a pro or serverless SQL warehouse. When you create or configure a Genie Agent, you must have at least CAN USE permission on the selected warehouse. Your compute credentials are embedded into the Genie Agent to provide warehouse access for all users. Data access is always evaluated using each end user's own Unity Catalog permissions. See [How data access works](<../concepts/_index.md>).
- **Capacity:** Each Genie Agent can support up to 200,000 conversations, and each conversation can include up to 10,000 messages.
