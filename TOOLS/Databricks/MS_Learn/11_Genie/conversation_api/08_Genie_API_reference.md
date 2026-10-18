---
id: "TOOLS/Databricks/MS_Learn/11_Genie/conversation_api/08_Genie_API_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the Genie Agents API - Genie API reference

[← Create or select a Genie Agent - Validation rules for serialized\_space](<07_Create_or_select_a_Genie_Agent_Val.md>) · [Best practices and limits →](<09_Best_practices_and_limits.md>) · section 8/9 of [Use the Genie Agents API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Use the Genie API to integrate Genie Agents into apps and deploy agents across workspaces, with links to the Agent mode and Conversation API references.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The preceding sections show how to prepare a Genie Agent and manage agents across workspaces. For starting conversations, sending messages, and retrieving results from Genie Agents, see the REST API reference:

- **Agent mode APIs**: Send prompts in Agent mode, stream its reasoning and SQL results, and receive final reports with citations. See the [Agent mode API reference](https://docs.databricks.com/api/genie/v1/agent-mode-create-response).
- **Chat mode APIs**: Start a Chat mode conversation, ask follow-up questions, and retrieve generated SQL, query results, and visualizations. See the [Conversation API reference](https://docs.databricks.com/api/genie/v1/conversation).
