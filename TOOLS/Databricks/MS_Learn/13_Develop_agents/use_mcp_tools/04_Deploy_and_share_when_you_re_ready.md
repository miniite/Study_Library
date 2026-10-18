---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/use_mcp_tools/04_Deploy_and_share_when_you_re_ready"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use MCP tools in a Python agent - Deploy and share when you're ready

[← Step 3: Run an agent with these tools](<03_Step_3_Run_an_agent_with_these_too.md>) · [overview ↑](<_index.md>) · section 4/4 of [Use MCP tools in a Python agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use MCP tools from a Python agent with LangGraph, the OpenAI Agents SDK, or the OpenAI client. Sign in, discover tools, and make a first call.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/use-mcp-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The local example runs as you. When you [deploy the agent on Databricks Apps](<../author_agent/_index.md>), [choose the identity it uses](<../agent_authentication/_index.md>): the app's service principal for shared access, or the calling user for per-user access.

For Databricks-provided or registered MCPs:

- [Grant the caller access](<../../12_Unity_Gateway/govern_mcp_service/_index.md>) to the MCP and its parent catalog and schema.
- [Configure per-user access](<../agent_authentication/05_Authenticate_to_MCP_Services.md#authenticate-to-mcp-services>) if your agent acts on behalf of a user.
- [Govern the MCP](<../../12_Unity_Gateway/govern_mcp_service/_index.md>) to restrict tools, apply policies, set rate limits, and monitor calls.

For legacy workspace servers or servers hosted on Databricks Apps, grant access to the underlying resources or app. See [Agent authentication](<../agent_authentication/_index.md>).

## Additional resources

- [Deploy an agent on Model Serving](<../deploy_agent/_index.md>).
- [Configure authentication for Model Serving agents](<../agent_authentication_model_serving/_index.md>).
