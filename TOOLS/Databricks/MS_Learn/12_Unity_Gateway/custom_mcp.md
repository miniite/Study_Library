---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/custom_mcp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/custom-mcp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom MCP servers

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/custom-mcp)

<!-- explainer:start -->
> **From Microsoft Learn** - Create an MCP server on Databricks Apps, call its first tool from an agent, and add your own Python tools or connect an existing REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/custom-mcp](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/custom-mcp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Build an MCP server on [Databricks Apps](<../19_Apps/databricks_apps.md>) so your agent can call your own tools. Databricks Apps provides the compute to run the server and an HTTPS URL for agents to connect to it.

## Choose your path

Choose one of these three ways to host an MCP server on Databricks Apps:

- [Build a server from the Starter template](#create-a-server) to write your own Python tools.
- [Expose a REST API as MCP tools](#rest-api-tools) if you already have an HTTP API.
- [Deploy an existing MCP server](#existing-server) if you already have server code.

## Build a server from the Starter template

The **MCP Server (Starter)** template includes a working health tool that you can call before adding your own Python code.

### Step 1: Find and deploy the template

Use a workspace that meets the [Databricks Apps requirements](<../19_Apps/configure_env.md#app-reqs>).

1. In your workspace, open **Unity Gateway** and select **MCPs**.
2. Click **+ MCP** and choose **Build a new MCP server**. The Databricks Apps creation page opens.
3. Find **Install from a template**. In this template gallery, select the **Agents** tab, then **MCP Server (Starter)**.
4. Review the resource, compute, and authorization settings. Click **Next** to continue through the setup.
5. Name the app `mcp-my-server` and click **Create app**. Use another name starting with `mcp-` if that name is taken. This prefix lets AI Playground recognize the MCP server.

Creating the app also deploys the template code. Wait for deployment to finish on the app's **Overview** page; this is where you find its URL and deployment status.

### Step 2: Call the first tool

Copy the app URL from its **Overview** page and append `/mcp`:

```text
https://<app-hostname>/mcp
```

[Connect your agent](#connect-your-agent) with this URL.

Ask your agent: **"Call the health tool."** Confirm that the tool returns `"status": "healthy"`.

### Step 3: Add your own tool

Add a tool that converts text to uppercase:

1. On the app's **Overview** page, follow **Edit in your IDE** to copy the source code to your computer and sync edits back to the workspace.
2. Open `server/tools.py`. Add this function inside `load_tools(mcp_server)`, alongside the existing tools:

   ```python
       @mcp_server.tool
       def uppercase(text: str) -> str:
           """Convert a string to uppercase."""
           return text.upper()
   ```
3. Sync your changes and [redeploy the app](<../19_Apps/deploy/_index.md>).
4. Reconnect your agent to load the updated tools. Ask it to call `uppercase` with `hello` and confirm the result is `HELLO`.

See the [Starter template source](https://github.com/databricks/app-templates/tree/main/mcp-server-hello-world) for the complete server.

## Expose a REST API as MCP tools

Use this option when you already have an HTTP API, such as a customer lookup API, and want your agent to call it. The **MCP Server (OpenAPI)** template provides tools to discover and call your API's endpoints.

### Step 1: Prepare the API

The template needs two things:

- **An API description:** Save your API's OpenAPI 3.x specification as `spec.json` and [upload it to a volume](<../06_Data_guides/volume_files/_index.md>). Place it at the volume root, outside any subfolder. See the [example specification](#example-openapi-specification).
- **An HTTP connection:** [Create a connection](<../06_Data_guides/http/_index.md>) that stores your API's authentication credentials, or use an existing one. Copy the connection name. Creating one requires `CREATE CONNECTION`.

### Step 2: Create the app

1. In **Unity Gateway**, select **MCPs**, click **+ MCP**, and choose **Build a new MCP server**.
2. On the Apps creation page, under **Install from a template**, select **Agents**, then **MCP Server (OpenAPI)**.
3. For the **uc-volume** resource, select the volume containing `spec.json`. This gives the app access to your API description.
4. Continue through the compute and authorization settings. Name the app `mcp-my-api` and click **Create app**.

### Step 3: Set the API connection

The app needs the HTTP connection name to authenticate requests to your API.

1. On the app's **Overview** page, follow **Edit in your IDE** to copy the source code to your computer and set up syncing to the workspace.
2. Open `app.yaml`. In the `env` section, find `UC_CONNECTION_NAME` and set its value to your connection's name:

   ```yaml
   - name: UC_CONNECTION_NAME
     value: my_api_connection
   ```

   Replace `my_api_connection` with your connection's name. Leave the other template settings unchanged.
3. Sync the updated file, then [redeploy the app](<../19_Apps/deploy/_index.md>). Wait for deployment to finish on **Overview**.

### Step 4: Make the first call

Each caller needs `USE CONNECTION` on the HTTP connection. If it uses per-user OAuth, sign in to the provider when prompted.

1. Copy the app URL from **Overview**, append `/mcp`, and [connect your agent](#connect-your-agent).
2. Ask your agent to call `list_api_endpoints`. Check that the result includes the endpoints in your specification.
3. Ask the agent to call a read-only endpoint and confirm that it returns data from your API.

See the [OpenAPI template source](https://github.com/databricks/app-templates/tree/main/mcp-server-open-api-spec) for configuration details.

### Example OpenAPI specification

This specification describes `GET /widgets`. Replace the URL and operations with your API's values:

```json
{
  "openapi": "3.1.0",
  "info": { "title": "Example API", "version": "1.0.0" },
  "servers": [{ "url": "https://api.example.com" }],
  "paths": {
    "/widgets": {
      "get": {
        "summary": "List widgets",
        "responses": { "200": { "description": "A list of widgets" } }
      }
    }
  }
}
```

## Deploy an existing MCP server

Host your existing MCP server on Databricks Apps.

### Step 1: Prepare your server

Your source folder needs:

- **An HTTP server:** Configure [Streamable HTTP](https://modelcontextprotocol.io/specification/latest/basic/transports/streamable-http). Listen on `0.0.0.0` and the port in [`DATABRICKS_APP_PORT`](<../19_Apps/system_env.md#default-variables>) (default `8000`). Note your MCP path, such as `/mcp`.
- **Dependencies:** Include the appropriate [dependency file](<../19_Apps/dependencies/_index.md>), such as `requirements.txt` for Python or `package.json` for Node.js.
- **A start command:** Add [`app.yaml`](<../19_Apps/app_runtime.md>) with the command that starts your server. For a Python entry point named `server.py`, use:

  ```yaml
  command: ['python', 'server.py']
  ```

### Step 2: Deploy and connect

1. In **Unity Gateway**, select **MCPs**, click **+ MCP**, and choose **Build a new MCP server**.
2. On the Apps creation page, choose **Create a custom app**. Name it with the `mcp-` prefix and complete the [app setup](<../19_Apps/create_custom_app.md>).
3. On the app's **Overview** page, follow **Edit in your IDE** to sync your source folder to the workspace.
4. Click **Deploy**, select the workspace folder, then click **Select** and **Deploy**. Wait for deployment to finish. See [Deployment instructions](<../19_Apps/deploy/_index.md>).
5. Copy the app URL and append your MCP path. [Connect your agent](#connect-your-agent) with that URL and call one of your server's tools to check the connection.

## Connect your agent

Use the MCP URL for the path you chose. For the Starter and OpenAPI templates, append `/mcp` to the app URL. For an existing server, use the MCP path configured in your server.

Choose your agent's setup guide:

- **Coding agents:** [Add the app with `ug mcp add --names "app:mcp-my-server"`](<coding_agent_mcp_skills/_index.md>). Replace `mcp-my-server` with your app's name.
- **Python agents:** Follow [Use MCP tools](<../13_Develop_agents/use_mcp_tools/_index.md>) with the app's MCP URL.
- **Other clients:** [Configure OAuth](<authentication_networking.md#connect-oauth>) with the same URL.

Callers need **CAN USE** on the app. See [Apps permissions](<../19_Apps/permissions.md>).

## Pricing and monitoring

Apps use [Databricks Apps pricing](https://www.databricks.com/product/pricing/databricks-apps). For deployment and request logs, see [Logging and monitoring for Databricks Apps](<../19_Apps/monitor/_index.md>).
