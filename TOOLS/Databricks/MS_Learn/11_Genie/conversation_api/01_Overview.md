---
id: "TOOLS/Databricks/MS_Learn/11_Genie/conversation_api/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the Genie Agents API - Overview

[← overview](<_index.md>) · [Getting started →](<02_Getting_started.md>) · section 1/9 of [Use the Genie Agents API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Use the Genie API to integrate Genie Agents into apps and deploy agents across workspaces, with links to the Agent mode and Conversation API references.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/conversation-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [Genie API](https://docs.databricks.com/api/genie/v1/genie-list-spaces) provides the following types of capabilities:

- **Chat mode APIs**: Enable natural language data querying in applications, chatbots, and agent frameworks. These APIs support stateful conversations created in Chat mode where users can ask follow-up questions and explore data naturally over time.
- **Agent mode APIs**: Enable developers to programmatically send prompts in Agent mode, stream the reasoning and SQL results, and receive final reports with citations.
- **Management APIs**: Enable programmatic creation, configuration, and deployment of Genie Agents across workspaces. Use these APIs for CI/CD pipelines, version control, and automated agent management.

This page explains how to prepare a well-curated Genie Agent and manage agents across workspaces so that the API returns reliable results. The agent provides the context that Genie uses to interpret questions and generate answers. If the agent is incomplete or untested, users might still receive incorrect results even with a correct API integration. For the runtime endpoints, request formats, and response formats, see the REST API reference linked in [Genie API reference](#genie-api-reference).

The setup examples on this page use the REST API directly. You can also call these APIs using the Azure Databricks SDKs. See [Databricks SDKs](<../../23_Developers/sdks.md>).

## Prerequisites

To use the Genie API, you must have:

- Access to a Azure Databricks workspace with the Databricks SQL entitlement.
- At least CAN USE privileges on a SQL pro or serverless SQL warehouse.
