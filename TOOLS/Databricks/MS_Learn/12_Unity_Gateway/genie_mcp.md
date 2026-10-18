---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/genie_mcp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-mcp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie One MCP server

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-mcp)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Genie One MCP server to ground any MCP client or agent in Genie's trusted insights about your Databricks data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-mcp](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/genie-mcp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Genie One MCP server is a Azure Databricks-provided [MCP](<mcp_tools.md>) that exposes Genie as a conversational tool over the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction), leveraging [Chat in Genie One](<../11_Genie/chat/_index.md>). An MCP client or agent sends a natural-language question, and Genie searches your enterprise data, writes SQL, and returns an answer grounded in [Genie Ontology](<../11_Genie/chat/_index.md>) with deep links back to your cited Azure Databricks sources.

Connect any MCP client or agent to ground its data questions in Genie's trusted insights. Clients that support [MCP Apps](https://github.com/modelcontextprotocol/ext-apps/) can render an interactive **View** that shows Genie's progress, visualizations, and results inline.

Unity Catalog permissions are always enforced, so users and agents can only query data they're allowed to access.

Use this server for analytics across your workspace: business questions asked in natural language, where accuracy depends on understanding what your data means. Genie resolves business terms, metric definitions, and table relationships through Genie Ontology, your governed semantic layer, which produces more accurate answers than an agent writing SQL directly against raw tables.

Tip

To query one curated Genie Agent from Python, use [AI Bridge tool examples](<../13_Develop_agents/structured_retrieval_tools/_index.md>). To query a specific agent over MCP, see the [Genie Agent MCP server](<genie_agent.md>).

## Access through Unity Gateway

The Genie One MCP server is a Azure Databricks-provided [MCP](<mcp_tools.md>), `system.ai.genie_one_mcp`, governed through [Unity Gateway](<../28_AI_governance/ai_gateway.md>).

Invoke the MCP at its Unity Gateway URL, with its fully qualified Unity Catalog name in the path:

```text
https://<workspace-hostname>/ai-gateway/mcp-services/system.ai.genie_one_mcp
```

When connecting with [on-behalf-of user authentication](<../13_Develop_agents/agent_authentication_model_serving/04_On_behalf_of_user_authentication.md#on-behalf-of-user-authentication>), include the `ai-gateway` OAuth scope. To control access and apply policies, see [Govern an MCP](<govern_mcp_service/_index.md>). To add the MCP to an agent, see [Use MCP tools in a Python agent](<../13_Develop_agents/use_mcp_tools/_index.md>). To connect external clients such as Cursor or Claude Desktop, see [Supported coding agents](<coding_agent_supported_agents.md>).

Note

The new Genie One MCP, `system.ai.genie_one_mcp`, is generally available. The previous Beta endpoint, `https://<workspace-hostname>/api/2.0/mcp/genie`, is deprecated and will be sunset on October 31, 2026. Move all workloads to the MCP before then. The deprecated endpoint uses the `genie` OAuth scope. To govern access with [MCP policies](<govern_mcp_service/_index.md>), use the `system.ai.genie_one_mcp` MCP in Unity Gateway.

## Connect a client such as Claude or ChatGPT

Point your client at the MCP URL above and authenticate with OAuth. Follow the setup for [coding agents](<coding_agent_supported_agents.md#connect-your-agent>) or [other MCP clients, including Claude and ChatGPT](<coding_agent_mcp_skills/02_Other_MCP_clients.md#other-mcp-clients>).

To view your MCPs and their URLs, go to your workspace and select **Unity Gateway** > **MCPs**.

## Available tools

The Genie One MCP server exposes the following tools. In practice, an agent invokes `genie_ask` (or `view_ask` on MCP Apps clients) to ask a question; the agent manages the remaining tools on your behalf as it works through the response.

| Tool | Description |
| --- | --- |
| `genie_ask` | Ask Genie a natural-language data question and start a response. Returns `conversation_id`, `response_id`, and `status`. Pass a `conversation_id` to continue a previous conversation. |
| `genie_poll_response` | Fetch the latest state of an in-flight or completed response, including progress steps, the final answer, and deep links to your Azure Databricks sources. |
| `genie_get_query_result` | Fetch the full SQL result, including column schema and rows, for a query Genie ran. |
| `genie_cancel_response` | Request cancellation of an in-flight Genie turn. |
| `view_ask` | Ask Genie a question and open the interactive View. Offered instead of `genie_ask` to MCP Apps clients, and preferred when available. |

## Ask a question

Because Genie runs an agent that searches data and executes SQL, answers are asynchronous. You (or your agent) invoke `genie_ask` with a question; the agent then manages the rest of the exchange automatically. A typical flow looks like this:

1. `genie_ask` starts the response and returns a `conversation_id` and `response_id` with `status: in_progress`. Genie continues working in the background.
2. The agent polls `genie_poll_response` until the response completes, surfacing `progress_steps` and a `narration_instruction` along the way to keep you informed.
3. When `status` is `completed` (or `incomplete` / `failed`), the agent returns the rendered answer, including an **Explore in Azure Databricks** deep link to the full conversation and any visualizations Genie produced.

To continue the same conversation, the follow-up question reuses the previous `conversation_id`.

## MCP App

The Genie One MCP server provides an [MCP App](https://github.com/modelcontextprotocol/ext-apps/), an extension that lets a server return an interactive view instead of plain text. On clients that support MCP Apps, the server returns an interactive **View**: a panel embedded in the client that shows Genie's progress, visualizations, and final answer as the conversation unfolds, rather than a text-only reply.

![The Genie One MCP App rendering a bar chart, summary metrics, and Genie Ontology citations inside Claude Desktop.](<../_media/genie_mcp_app_view_a80cce_943a98.png>)

*The Genie One MCP App rendering a bar chart, summary metrics, and Genie Ontology citations inside Claude Desktop.*

No additional setup is required. Clients that support MCP Apps automatically get the interactive View. Clients that don't continue to receive text results.

## Considerations

- **Permissions**: Unity Catalog permissions are enforced on every request, so results are scoped to what the user can access.
- **User authentication**: [On-behalf-of user OAuth authentication](<../13_Develop_agents/agent_authentication_model_serving/04_On_behalf_of_user_authentication.md#on-behalf-of-user-authentication>) is recommended, following data governance best practices and allowing for smooth clickthrough to Genie sources. Service principal authentication is also supported for programmatic and automated workloads.
- **Configuration**: The server honors your Genie One configuration in Azure Databricks. Tune and configure Genie's behavior there. See [Chat in Genie One](<../11_Genie/chat/_index.md>).
- **Polling cadence**: Wait for the prior `genie_poll_response` call to complete before polling again.
- **Result size**: To protect the model's context window, `genie_ask` and `genie_poll_response` return truncated query results. When an agent needs the complete result, it can call `genie_get_query_result` to retrieve the full schema and rows. Very large results are still subject to a size limit; if it's exceeded, the response is truncated.
- **SQL warehouse**: To run queries on a specific SQL warehouse, pass `warehouse_id` in the `_meta` parameters on `genie_ask` or `view_ask`.
- **Pricing**: The Genie One MCP server uses [Chat in Genie One](<../11_Genie/chat/_index.md>). See [Genie pricing](https://www.databricks.com/product/pricing/genie).

## Additional resources

- [Supported coding agents](<coding_agent_supported_agents.md>) to connect a coding agent.
- [Other MCP clients](<coding_agent_mcp_skills/02_Other_MCP_clients.md#other-mcp-clients>) to connect Claude, ChatGPT, or another client.
- [Use MCP tools in a Python agent](<../13_Develop_agents/use_mcp_tools/_index.md>) to add the Genie One MCP to an agent you build in code, then deploy it.
- [Govern an MCP](<govern_mcp_service/_index.md>) to grant access and apply policies.
- [MCPs](<mcp_tools.md>) for an overview of MCPs on Azure Databricks.
