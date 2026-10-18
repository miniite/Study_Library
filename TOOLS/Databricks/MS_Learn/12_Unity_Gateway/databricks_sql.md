---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/databricks_sql"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/databricks-sql"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL MCP server

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/databricks-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Databricks SQL MCP server to run AI-generated SQL against Unity Catalog tables from AI coding tools, and select a warehouse with \_meta parameters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/databricks-sql](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/databricks-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SQL MCP server lets agents run AI-generated SQL against your Unity Catalog tables to read and write data, with access governed by Unity Catalog permissions. Queries run asynchronously: the agent calls the tool to start a query, then polls until the response completes.

Important

To use `system.ai.dbsql`, `system.ai.sandbox`, or `system.ai.web_search`, an account admin must enable the **Unity Gateway** beta from the account console **Previews** page. See [Manage account previews](<../25_Administration/manage_previews.md#account>).

Use this server for development and data engineering: running a specific query you or your coding agent wrote, inspecting schemas, validating SQL syntax, and authoring data pipelines from AI coding tools. It gives you deterministic control over the exact SQL that runs.

The MCP permits reads and writes by default. To make it read-only, set `disallow_writes` to `true` in the built-in `system.ai.dbsql_policy` policy. See [Apply a policy](<govern_mcp_service/_index.md>).

## Genie One MCP versus Databricks SQL MCP servers

For business questions asked in natural language, Databricks recommends the [Genie One MCP server](<genie_mcp.md>). Genie resolves business terms through Genie Ontology, your governed semantic layer. This produces more accurate answers than an agent writing SQL directly against raw tables.

Use the Databricks SQL MCP server when you need to run a specific query you or your coding agent wrote, such as validating syntax or authoring a pipeline.

To ask questions scoped to a single curated [Genie Agent](<../11_Genie/genie_agents.md>), use the [Genie Agent MCP server](<genie_agent.md>). For a comparison of all three servers, see [Choose between Genie One, Genie Agent, and Databricks SQL MCP servers](<built_in_mcp_services/_index.md>).

## Connect your agent

Use this URL with your [coding agent's setup guide](<coding_agent_supported_agents.md#connect-your-agent>) or [Python agent setup](<../13_Develop_agents/use_mcp_tools/_index.md>):

| URL pattern | OAuth scope |
| --- | --- |
| `https://<workspace-hostname>/ai-gateway/mcp-services/system.ai.dbsql` | `ai-gateway` |

Ask your agent to run `SELECT 1 AS result`. Confirm that it calls the MCP tool and returns `1`.

## `_meta` parameters

`_meta` parameters are configuration values that you preset in your agent code to set the MCP server's behavior deterministically, rather than letting the LLM generate them dynamically at tool-call time. The Databricks SQL MCP server supports the following `_meta` parameter:

| Parameter name | Type | Description |
| --- | --- | --- |
| `warehouse_id` | `str` | The ID of the SQL warehouse to use for executing queries. Example: `"a1b2c3d4e5f67890"` If not specified, the system automatically selects a warehouse based on resources and permissions. |

### Example: specify a SQL warehouse for Databricks SQL queries

This example shows how to use the `warehouse_id` `_meta` parameter to specify which SQL warehouse runs queries from the Databricks SQL MCP server using the official [Python MCP SDK](https://modelcontextprotocol.io/specification/2025-11-25/basic#meta).

In this scenario, you want to:

- Use a specific SQL warehouse for query execution instead of letting the system select one automatically
- Verify consistent performance by routing queries to a dedicated warehouse

To run this example, [set up your Python environment for managed MCP development](<../13_Develop_agents/use_mcp_tools/_index.md>):

To find your SQL warehouse ID, see [Connect to a SQL warehouse](<../18_Compute/sql_warehouse.md>).

```python
# Import required libraries for MCP client and Databricks authentication
import asyncio
from databricks.sdk import WorkspaceClient
from databricks_mcp.oauth_provider import DatabricksOAuthClientProvider
from mcp.client.streamable_http import streamablehttp_client
from mcp.client.session import ClientSession
from mcp.types import CallToolRequest, CallToolResult

async def run_dbsql_tool_call_with_meta():
    # Initialize Databricks workspace client for authentication
    workspace_client = WorkspaceClient()

    # Construct the MCP server URL for DBSQL
    # Replace <workspace-hostname> with your workspace hostname
    mcp_server_url = "https://<workspace-hostname>/ai-gateway/mcp-services/system.ai.dbsql"

    # Establish connection to the MCP server with OAuth authentication
    async with streamablehttp_client(
        url=mcp_server_url,
        auth=DatabricksOAuthClientProvider(workspace_client),
    ) as (read_stream, write_stream, _):

        # Create an MCP session for making tool calls
        async with ClientSession(read_stream, write_stream) as session:
            # Initialize the session before making requests
            await session.initialize()

            # Create the tool call request with warehouse_id in _meta
            request = CallToolRequest(
                method="tools/call",
                params={
                    # Tool name for executing SQL queries
                    "name": "execute_sql",

                    # Dynamic arguments - typically provided by your AI agent
                    "arguments": {
                        "query": "SELECT * FROM my_catalog.my_schema.my_table LIMIT 10"
                    },

                    # Meta parameters - specify which warehouse to use
                    "_meta": {
                        "warehouse_id": "a1b2c3d4e5f67890"  # Your SQL warehouse ID
                    }
                }
            )

            # Send the request and get the response
            response = await session.send_request(request, CallToolResult)
            return response

# Execute the async function and get results
response = asyncio.run(run_dbsql_tool_call_with_meta())
```

## Limitations

- **No semantic context.** The server runs the SQL it's given. It doesn't resolve business terms, metric definitions, or table relationships, so an agent must infer them from schemas alone. For analytics questions asked in natural language, use the [Genie One MCP server](<genie_mcp.md>), which grounds answers in Genie Ontology.
- **Result size.** The server truncates large result sets in tool responses to avoid exhausting the model's context window. Return fewer rows and columns, or aggregate in SQL, to keep results within the limit.
- **Asynchronous execution.** Queries don't return synchronously. The agent starts a query, then polls until it completes, so it must handle in-progress states.

## Legacy workspace endpoint

For existing integrations, use `https://<workspace-hostname>/api/2.0/mcp/sql` with the `sql` OAuth scope. This endpoint uses the [Managed MCP Servers workspace preview and underlying resource permissions](<built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>).
