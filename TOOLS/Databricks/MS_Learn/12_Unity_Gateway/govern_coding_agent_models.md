---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_coding_agent_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-coding-agent-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Control a coding agent's model access with Unity Gateway

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-coding-agent-models)

<!-- explainer:start -->
> **From Microsoft Learn** - Route external coding agents like Claude Code, Codex, Cursor, and Gemini CLI through governed model services in Unity Gateway, then control access and cap spend.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-coding-agent-models](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-coding-agent-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you connect an external coding agent, such as Claude Code, Codex, Cursor, or Gemini CLI, to large language models (LLMs) governed by [Unity Gateway](<../28_AI_governance/ai_gateway.md>). You then control who can access those models and how much the agent can consume and spend. Instead of each developer pasting a provider API key into their tool, every request routes through a Unity Gateway [model service](<model_services/_index.md>). Unity Catalog controls who can use which models, and Unity Gateway enforces limits and records usage and cost.

By the end of this tutorial, you have:

- A coding agent that sends every model request through Unity Gateway using your Azure Databricks credentials, with no provider API key on the developer's machine.
- Central records of the agent's usage and cost, subject to the rate limits and permissions you set on the model service.

## Prerequisites

- A workspace enabled for Unity Catalog. See [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).
- A model service to route traffic to, and `EXECUTE` on it. Azure Databricks-hosted models are available as ready-to-use model services out of the box. See [Custom model services](<model_services/_index.md>). To govern a model you manage yourself, create one first. See [Create a custom model service](<model_services/_index.md>) .
- The [Azure Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install), authenticated to your workspace.
- Your Azure Databricks workspace URL, in the form `https://<workspace-url>`.

## Step 1: Connect your coding agent

You can connect the agent in one of two ways:

- **[Unity Gateway CLI](https://github.com/databricks/unity-gateway) (recommended)**: An open-source launcher that handles OAuth and writes each agent's configuration file, including the model service base URL and model. You don't manage API keys or endpoints by hand.
- **Manual configuration**: Set the model service base URL and model yourself in the tool's built-in settings (Claude Code, Codex, Cursor, or Gemini CLI). See [Supported coding agents](<coding_agent_supported_agents.md>).

This section uses the Unity Gateway CLI. Install it, then run the agent you want:

```bash
uv tool install git+https://github.com/databricks/unity-gateway
```

### Claude Code

```bash
ug claude
```

### Codex

```bash
ug codex
```

To run in non-interactive mode, pass the agent's own flag through the Unity Gateway CLI:

```bash
ug codex --full-auto
```

### Gemini CLI

```bash
ug gemini
```

### OpenCode

```bash
ug opencode
```

### Copilot

```bash
ug copilot
```

On first run, the Unity Gateway CLI prompts for your workspace URL and authenticates; later runs go straight to the agent.

## Step 2: Govern the agent's model access

You can govern a model service like any other Unity Catalog securable: grant `EXECUTE` to control who can use it, and use Unity Gateway to cap request volume and spend. Set up any of the following:

- **Manage who can access the model**: In Catalog Explorer, open the model service and grant `EXECUTE` to users or groups on the **Permissions** tab.
- **Cap request volume**: In Catalog Explorer, on the model service's **Overview** tab, click **Set up** under **Rate limits**. Set a requests-per-minute (QPM) or tokens-per-minute (TPM) [rate limit](<rate_limits.md>) for all requests on the endpoint, or per user.
- **Set a spend budget**: An account administrator can create a [budget](<budgets.md>) scoped to all Unity Gateway endpoints. The budget aggregates spend across your model services; set an alert threshold to be notified, or to block usage, before costs exceed it.

## Step 3: Verify that traffic is governed

Confirm that the agent's requests route through Unity Gateway and are recorded:

- **From the agent**: Send a prompt. The agent responds using the model you configured, with no provider API key on your machine.
- **From the usage system table**: Query [usage tracking](<usage_tracking/_index.md>) to confirm that your model service records the requests:

  ```sql
  SELECT service_name, requester, status_code, COUNT(*) AS calls
  FROM system.ai_gateway.usage
  WHERE service_type = 'MODEL_SERVICE'
  GROUP BY service_name, requester, status_code
  ORDER BY calls DESC;
  ```

To analyze spend in more detail, see [Analyze Unity Gateway cost](<cost_observability/_index.md>).

## Next steps

- [Tracing](<coding_agent_observability.md#tracing>)
- [Tutorial: Control a coding agent's GitHub MCP access](<govern_coding_agent_tutorial.md>)
- [Tutorial: Add service policy guardrails to a model service](<moderate_tutorial/_index.md>)
- [Discover and govern access to model services](<govern_model_services.md>)
