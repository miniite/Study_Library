---
id: "TOOLS/Databricks/MS_Learn/11_Genie/mcp/03_Add_MCP_servers_to_Genie_Code_manu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-code/mcp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Genie Code to MCP servers - Add MCP servers to Genie Code manually

[← Use native connectors for third-party data sources](<02_Use_native_connectors_for_third_pa.md>) · [overview ↑](<_index.md>) · section 3/3 of [Connect Genie Code to MCP servers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Connect Genie Code to MCP servers and native connectors for Google Workspace, Microsoft 365, Atlassian, Glean, Slack, and GitHub.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-code/mcp](https://learn.microsoft.com/en-us/azure/databricks/genie-code/mcp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To connect Genie Code to an MCP server, add it in your Genie Code settings:

1. Open Genie Code settings. In the Genie Code pane, click **![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) Settings**.
2. Under **MCP Servers**, click **![New icon.](<../../_media/plusicon_83f045_936c65.svg>) Add Server**.
3. Select the MCP servers you want to add. You can select Databricks managed MCP servers or external MCP servers:
   - **UC MCP Service**: Select a service from **Select a UC MCP Service**. Use an MCP Service for an external server registered in Unity Catalog. See [External MCP servers](<../../12_Unity_Gateway/register_mcp_service.md>).
     - For per-user OAuth, [sign in to the service](<../../12_Unity_Gateway/register_mcp_service.md#authenticate>) before using it.
     - For help creating a custom GitHub MCP server, see [Search GitHub code with Genie Code](<../github_mcp.md>).
   - **[Unity Catalog function](<../../13_Develop_agents/create_custom_tool/_index.md>)**: Select the schema for the function. This allows Genie Code to use functions to run predefined SQL queries.
   - **[AI Search](<../../13_Develop_agents/ai_search/_index.md>)**: Select the schema for the index. This allows Genie Code to query the AI Search index to find relevant documents.
   - **[Genie Agent](<../genie_agents.md>)**: Select the Genie Agent. The Genie MCP invokes Genie as a tool, allowing you to query the Genie Agent to analyze data using natural language.
   - **[Custom MCP server](<../../12_Unity_Gateway/custom_mcp.md>)**: Select the [Databricks App](<../../19_Apps/databricks_apps.md>) to use as a custom MCP server. This allows you to use any custom-defined tools. The following requirements apply:
     - Your app must be deployed in the same workspace that you are trying to connect to it from.
     - The MCP server must be accessed at `https://<server-url>/mcp`.
     - Your app must be stateless. For example, set `mcp_app = mcp_server.http_app(stateless_http=True)`.
     - If you run into CORS errors, you might need to add your workspace URL to your app's list of allowed origins. For example, set `app.add_middleware(CORSMiddleware, allow_origins=ALLOWED_ORIGINS, allow_credentials=True, allow_methods= ["*"], allow_headers= ["*"])`.
4. Click **Save**.

After they've been added, MCP servers are immediately available to Genie Code. You can start using them without changing your prompts or instructions. Genie Code automatically draws on these servers when relevant.

You can choose which tools and servers to enable or disable in your Genie Code settings.

For compliance guidance for connected applications, see [External provider requirements](<../../12_Unity_Gateway/built_in_mcp_services/_index.md>).

## Limitations

- External MCP servers are only available in regions where Model Serving is supported. See [Model serving features availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).
