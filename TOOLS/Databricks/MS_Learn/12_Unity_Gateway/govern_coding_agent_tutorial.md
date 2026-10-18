---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_coding_agent_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-coding-agent-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Control a coding agent's GitHub MCP access

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-coding-agent-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Govern a coding agent's GitHub access with the built-in system.ai.github MCP Service in Unity Catalog: block writes, share access, and audit every call.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-coding-agent-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-coding-agent-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you govern a coding agent's access to GitHub using Unity Catalog and [AI Gateway](<../28_AI_governance/ai_gateway.md>). Suppose your team uses a coding agent such as Claude Code or Cursor to read repositories and pull requests, but you want to block write operations and audit every tool call.

You use the [`system.ai.github` MCP Service](<built_in_mcp_services/_index.md>) that Azure Databricks provides, so you don't host or register an MCP server or create a Unity Catalog connection. You attach a built-in [service policy](<../27_Unity_Catalog/service_policies/_index.md>) to block write operations, grant your team access, connect a coding agent, and confirm that every tool call is logged.

## Prerequisites

- A workspace enabled for Unity Catalog. See [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).
- The **Unity Gateway** beta features enabled for your account. An account admin can enable them from the account console **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).
- Permission to [call and share `system.ai.github`](<govern_mcp_service/_index.md>) and [attach policies](<govern_mcp_service/_index.md>).
- To use the REST API in [Step 1](#step-1), authenticate the [Azure Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) to your workspace.
- If your workspace uses a restricted serverless network policy, an account admin must allow the [destinations required by the GitHub MCP Service](<authentication_networking.md#allow-destinations>).

## Step 1: Block write operations with a built-in policy

Attach the built-in GitHub service policy and enable **Disallow writes**. This blocks tools that create, modify, or delete data on GitHub while allowing read-only tools. The policy is platform-managed, so you don't need to write a policy function.

### UI

1. In the workspace sidebar, click **AI Gateway**.
2. On the **MCPs** tab, select `system.ai.github`.
3. Open the **Policies** tab, then click **New policy**.
4. Enter a policy name, such as `block_github_writes`.
5. Under **Guardrail type**, select **GitHub**.
6. Select **Disallow writes**, then click **Create policy**.

### REST API

The API policy uses the `system.ai.github_policy` handler with `disallow_writes` set to `true`:

```bash
databricks api patch \
  "/api/2.1/unity-catalog/mcp-services/system.ai.github?update_mask=config.service_policies" \
  --json '{
    "config": {
      "service_policies": [
        {
          "name": "block_github_writes",
          "policy_type": "POLICY_TYPE_BUILTIN",
          "handler": "system.ai.github_policy",
          "options": { "disallow_writes": "true" }
        }
      ]
    }
  }'
```

The `PATCH` replaces the service's policy list. If the service already has policies, include them in `service_policies` so they remain attached.

With the policy attached, a `tools/call` for a write tool is rejected, including tools that create pull requests. To allow selected write tools while blocking destructive operations, create a [custom service policy](<../27_Unity_Catalog/create_service_policy/_index.md>) instead. For more about the available services and policy controls, see [Databricks-provided MCP Services](<built_in_mcp_services/_index.md>) and [Service policies](<../27_Unity_Catalog/service_policies/_index.md>).

## Step 2: Share the MCP Service with your team

Follow [Share an MCP](<govern_mcp_service/_index.md>) to give your team, such as `dev_team`, access to `system.ai.github`. That guide covers administrator permissions and inherited access for Databricks-provided MCPs.

## Step 3: Connect your coding agent

Install an [MCP-capable coding agent](<coding_agent_supported_agents.md>) if you don't already have one. Use the Unity Gateway CLI (`ug`) to configure the gateway connection and launch the agent on your device. For example, `ug claude` opens Claude Code with that configuration. To configure a client yourself, follow the manual setup below.

1. If `ug` isn't installed, install it and check the version. You need Python 3.12 or later and [`uv`](https://docs.astral.sh/uv/getting-started/installation/). See the [coding agent quickstart](<coding_agent_quickstart.md>) for installation details.

   ```bash
   uv tool install git+https://github.com/databricks/unity-gateway
   ug --version
   ```
2. Configure your coding agent for your workspace and sign in when prompted. If your device is already configured, skip this step.

   ```bash
   ug configure --workspace https://<workspace-hostname>
   ```
3. Add the GitHub MCP Service to your configured agents. If your admin's published configuration already added it, skip this step.

   ```bash
   ug mcp add --names system.ai.github
   ```
4. Confirm that the service appears in your configured connections:

   ```bash
   ug mcp list
   ```
5. Launch or restart your agent to use the service. For example, launch Claude Code:

   ```bash
   ug claude
   ```

   In Claude Code, enter `/mcp` to check the connection status. For other launch commands and MCP setup options, see [Add tools and skills](<coding_agent_mcp_skills/_index.md>) and the [ug CLI reference](<coding_agent_ug_cli.md>).

For manual setup, choose your client in [Supported coding agents](<coding_agent_supported_agents.md>). Use this MCP endpoint for the built-in service:

```
https://<workspace-url>/ai-gateway/mcp-services/system.ai.github
```

For invocation examples, including the OpenAI Agents SDK, see [Use MCP tools in a Python agent](<../13_Develop_agents/use_mcp_tools/_index.md>).

## Step 4: Confirm activity is governed and logged

Verify that governance is working from both ends:

- **Policy enforcement**: From the agent, a read-only tool succeeds, while a write tool, such as one that creates a pull request, is rejected with a policy error.
- **Usage logging**: Query the usage system table to confirm calls are recorded:

  ```sql
  SELECT service_name, mcp_metadata.tool_name AS tool_name, status_code, COUNT(*) AS calls
  FROM system.ai_gateway.usage
  WHERE service_type = 'MCP_SERVICE'
    AND service_name = 'system.ai.github'
  GROUP BY service_name, mcp_metadata.tool_name, status_code
  ORDER BY calls DESC;
  ```

For more about monitoring, see [Monitor usage](<govern_mcp_service/_index.md>).

## Next steps

- [MCPs](<mcp_tools.md>)
- [Service policies for AI securables](<../27_Unity_Catalog/service_policies/_index.md>)
- [Monitor all AI activity using the unified trace table](<unified_trace_table/_index.md>)
- [AI governance in Unity Catalog](<../28_AI_governance/ai_gateway.md>)
