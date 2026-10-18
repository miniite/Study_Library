---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/unstructured_retrieval_tools/05_Query_an_AI_Search_index_using_MCP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect agents to unstructured data - Query an AI Search index using MCP (legacy)

[← Read files from a Unity Catalog volume](<04_Read_files_from_a_Unity_Catalog_vo.md>) · [Query Databricks AI Search using UC functions (deprecated) →](<06_Query_Databricks_AI_Search_using_U.md>) · section 5/7 of [Connect agents to unstructured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Use Custom Agents to create agent tools to query unstructured data sources, such as a document corpus, using AI Search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/unstructured-retrieval-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The AI Search MCP server uses a [legacy workspace MCP endpoint](<../../12_Unity_Gateway/built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>). It requires an index with Azure Databricks managed embeddings. See [Create AI Search endpoints and indexes](<../create_ai_search/_index.md>).

The legacy workspace MCP URL for AI Search is `https://<workspace-hostname>/api/2.0/mcp/ai-search/{catalog}/{schema}/{index_name}`. Connect to it and list the tools it exposes:

```python
from databricks.sdk import WorkspaceClient
from databricks_mcp import DatabricksMCPClient

workspace_client = WorkspaceClient()
host = workspace_client.config.host

mcp_client = DatabricksMCPClient(
    server_url=f"{host}/api/2.0/mcp/ai-search/<catalog>/<schema>/<index-name>",
    workspace_client=workspace_client,
)
tools = mcp_client.list_tools()
```

To build and deploy an agent that uses this server, see [Use MCP tools in a Python agent](<../use_mcp_tools/_index.md>). Grant the agent `SELECT` on the index's Unity Catalog securable.

AI Search was formerly Vector Search. The previous `/api/2.0/mcp/vector-search/` URL prefix still works.
