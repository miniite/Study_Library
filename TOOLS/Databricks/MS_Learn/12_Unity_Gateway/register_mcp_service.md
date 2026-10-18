---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/register_mcp_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/register-mcp-service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External MCP servers

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/register-mcp-service)

<!-- explainer:start -->
> **From Microsoft Learn** - Register an external MCP server from the MCPs page, test a tool, and connect it to your agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/register-mcp-service](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/register-mcp-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Register a self-hosted or third-party MCP server so your team can use it through Unity Gateway. Create its connection as part of registration.

For a server that Azure Databricks already provides, choose a [Databricks-provided MCP](<built_in_mcp_services/_index.md>). For automated setup, see the [API and SDK reference](<mcp_service_reference/_index.md>).

## Before you begin

You need:

- A Unity Catalog-enabled workspace and the **Workspace access** entitlement. Users with **Consumer access** can't register an MCP.
- An MCP server that supports [Streamable HTTP](https://modelcontextprotocol.io/specification/latest/basic/transports/streamable-http), its URL, and its authentication details.
- `USE CATALOG` and `USE SCHEMA` on the parent catalog and schema, and `CREATE SERVICE` on the schema.
- `CREATE CONNECTION` on the schema to create a connection, or `USE CONNECTION` on an existing connection.
- Network access from the workspace to the server. See [MCP authentication and networking](<authentication_networking.md#networking>).

The workspace must be in a [region that supports Model Serving](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).

## Step 1: Register the server

1. In your workspace, open **Unity Gateway**, select **MCPs**, and click **+ MCP**.
2. Choose **Connect an existing MCP server**.
3. Choose a catalog and schema, and enter an MCP name. The name can't be changed after creation.
4. Select an existing HTTP connection, or click **Create new connection**:
   - Enter the MCP server URL.
   - Choose the authentication method and enter the provider's credentials. For supported providers, use [managed OAuth](<managed_oauth.md>).
   - If you use OAuth with your own OAuth app, add `https://<workspace-hostname>/login/oauth/http.html` to the app's allowed redirect URLs. Some providers reject sign-in without it. For each authentication method's fields, see [Create a connection to the external service](<../06_Data_guides/http/_index.md>).
   - Click **Create & load tools** to save the connection and discover its tools.
5. Under **Tools**, click **Login** if prompted and sign in to the provider. Then choose the tools to expose. See [Tool selection](<govern_mcp_service/_index.md>) for filtering options.
6. Click **Create MCP Service**.

Use a schema-level connection for new MCPs. If you already have a metastore-level connection, click **Use a metastore-level connection** to select it. For a server from Marketplace, follow [Install an MCP server](<../10_Data_sharing/get_started_consumer/_index.md>).

## Step 2: Test a tool

Test with AI Playground:

1. Open [AI Playground](<../04_Get_started_tutorials/gen_ai_llm_agent.md>) and choose a model with **Tools enabled**.
2. Open **Tools**, click **+ Add tool**, and select **MCP Servers**.
3. Select **External MCP servers**, then your MCP.
4. Ask the model to use a read-only tool. Confirm that it makes a tool call and returns the expected result.

For command-line tests, use the examples under **Get started** on the MCP's detail page. If a call fails, see [MCP authentication and networking](<authentication_networking.md>).

## Step 3: Connect your agent

Use the MCP's full name, `<catalog>.<schema>.<service>`, in your agent's setup:

- [Claude Code, Codex, Cursor, and other coding agents](<coding_agent_supported_agents.md#connect-your-agent>)
- [Python agents](<../13_Develop_agents/use_mcp_tools/_index.md>)

Clients that require a server URL use:

```text
https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service>
```

## Limitations

- You can register external MCP servers. Registering Genie, Databricks Apps, or Unity Catalog entity sources as your own MCP isn't supported. Use a [Databricks-provided MCP](<built_in_mcp_services/_index.md>) or [connect directly to your server on Databricks Apps](<custom_mcp.md>).
- SQL commands such as `CREATE MCP SERVICE` aren't supported.
- Unity Catalog Global Search doesn't surface MCPs. Find them on the **MCPs** page.

## Next steps

- [Share the MCP with your team](<govern_mcp_service/_index.md>).
- [Govern tools, policies, and usage](<govern_mcp_service/_index.md>).
- [Update or delete the MCP](<govern_mcp_service/_index.md>).
- [Automate with the API, CLI, SDKs, Terraform, or bundles](<mcp_service_reference/_index.md>).
