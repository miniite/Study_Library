---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/supervisor_api/03_Step_3_Optional_Connect_to_third_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervisor API (deprecated) - Step 3 (Optional): Connect to third party services with system managed connections

[← Step 2: Add hosted tools to run the agent loop](<02_Step_2_Add_hosted_tools_to_run_the.md>) · [Step 4 (Optional): Add a client-side function tool →](<04_Step_4_Optional_Add_a_client_side.md>) · section 3/8 of [Supervisor API (deprecated)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to use the Supervisor API to build custom agents with hosted tools, background mode, and model portability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides system managed connections for popular third party services such as Google Drive, GitHub, Atlassian, SharePoint, and Glean. These connections are a quick alternative to setting up your own [external MCP server](<../../12_Unity_Gateway/register_mcp_service.md>). You can still use the `uc_connection` tool type to connect to any external MCP server you've configured yourself.

System managed connections require the **Third Party Connectors for Agents** Beta to be enabled in your workspace. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

The following connectors are supported:

| Connector | Description |
| --- | --- |
| `system_ai_agent_google_drive` | Search and read files from Google Drive. |
| `system_ai_agent_github_mcp` | Access GitHub repositories, issues, and pull requests. |
| `system_ai_agent_atlassian_mcp` | Search and manage Atlassian resources (Jira, Confluence). |
| `system_ai_agent_sharepoint` | Search and read files from SharePoint. |
| `system_ai_agent_glean_mcp` | Search across enterprise content indexed by Glean. |

Pass a connector in the `tools` array using the `uc_connection` tool type with the `name` field set to the connector name:

```python
response = client.responses.create(
  model="databricks-claude-sonnet-4-5",
  input=[{"type": "message", "role": "user", "content": "List my open GitHub pull requests."}],
  tools=[
    {
      "type": "uc_connection",
      "uc_connection": {
        "name": "system_ai_agent_github_mcp"
      }
    }
  ],
)
```

### User-to-machine (U2M) authentication

Each user authenticates individually. OAuth tokens are not shared between users. On the first request that uses a connector the user hasn't authenticated, the response completes with `status: "failed"` and an `oauth` error containing a login URL:

```json
{
  "status": "failed",
  "error": {
    "code": "oauth",
    "message": "Failed request to <connector>. Please login first at <login-url>."
  }
}
```

Open the URL in a browser, complete the OAuth flow, then re-run the same request.
