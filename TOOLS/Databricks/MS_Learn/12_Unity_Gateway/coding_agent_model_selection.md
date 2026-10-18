---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_model_selection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-model-selection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Select models or use Smart Routing

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-model-selection)

<!-- explainer:start -->
> **From Microsoft Learn** - Choose a model for your coding agent at launch or during a session, or let Smart Routing pick one, with the Unity Gateway CLI or Omnigent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-model-selection](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-model-selection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Gateway lets you use different models in your coding agent. Choose a model when you start, switch while you work, or let Smart Routing select one for your task.

## Choose a model

`ug` discovers the models available through your workspace. What you can choose depends on the agent's model support, your organization's configuration, and the access granted to you.

### Choose a model at launch

Add `--model` to your agent's launch command, using the full name of a model available to you:

```bash
ug claude --model system.ai.claude-sonnet-4-6
ug codex --model system.ai.gpt-5-5
```

The agent opens with that model, ready for your usual workflow. Without `--model`, it starts with its configured default.

To cut per-token cost for routine work, launch on an open source model, such as `system.ai.glm-5-2`:

```bash
ug codex --model system.ai.glm-5-2
```

With OpenCode, run `ug opencode` and select an open source model such as `system.ai.glm-5-2`. To see which agents support open models, see [Supported coding agents](<coding_agent_supported_agents.md>). For the cost rationale, see [Control spending](<coding_agent_costs.md#open-models>).

To route through your organization's registered provider account instead, pass its Unity Catalog name to `--provider`. See [Bring your own model providers](<coding_agent_bring_your_own_providers.md#bring-your-own-model-providers>).

### Switch models during a session

In most coding agents, enter:

```text
/model
```

Select a model from the picker and continue working. You can use a faster model for routine edits and switch to a more capable model for a complex task.

The command varies by agent. If `/model` isn't available, check your agent's help menu for its model picker.

## Use Smart Routing

Important

Smart Routing is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). An account admin must enable the **Enhanced Unity Gateway** preview from the account console **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

Smart Routing selects the lowest-cost model capable of handling your task, so you don't choose a model for every request. It works with Claude Code and Codex.

### Requirements

- The **Enhanced Unity Gateway** preview enabled for your account. An account admin enables it from the account console **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>). Allow 1–2 minutes after enablement for it to propagate to your workspace.
- `EXECUTE` access to every candidate model Smart Routing can select. Smart Routing chooses only among `system.ai`-prefixed model services. If access is missing, routing fails with an error that identifies the required models.

- A Azure Databricks workspace in an [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).

### Use Smart Routing with the Unity Gateway CLI

If your admin enables Smart Routing in your agent's workspace configuration, `ug` applies it automatically. Launch your agent as usual:

```bash
ug claude
ug codex
```

To turn on Smart Routing yourself for a launch, add `--enable-smart-routing`:

```bash
ug claude --enable-smart-routing
ug codex --enable-smart-routing
```

To turn it off again, launch with `--disable-smart-routing`.

After you submit your first prompt, Smart Routing selects a model for the session. A notice in the agent shows the selected model and, when available, the reason for the choice:

```text
Using Unity Gateway Smart Router.
Selected Model : <model name>
Reason : <reason for the selection>
```

The agent continues with the selected model. If it delegates work to subagents, each subagent's task is routed independently and can use a different model.

To choose the model yourself, launch with `--model`. An explicit model selection takes precedence over Smart Routing for that launch.

### Use Smart Routing in Omnigent

Omnigent can select both the coding harness and the model for a task, including work delegated to subagents. Use version v0.8.0 or later.

Configure Claude Code and Codex for your Azure Databricks workspace:

```bash
omni setup
```

Connect your computer to the Omnigent server:

```bash
omni host --server <workspace-url>
```

Replace `<workspace-url>` with your Azure Databricks workspace URL.

In the Omnigent UI, select **Smart Routing** as the harness to let it choose both the harness and model:

![Selecting Smart Routing as the harness in Omnigent](<../_media/smart_routing_omnigent_harness_a77858_c1c9bc.png>)

To keep Claude Code or Codex, select that harness, open its gear menu, and choose **Smart Routing** for the model:

![Selecting Smart Routing as the model in Omnigent](<../_media/smart_routing_omnigent_model_262946_86549a.png>)

You can also enable model routing from the CLI for a chosen harness:

```bash
omni claude --smart-routing --server <workspace-url>
omni codex --smart-routing --server <workspace-url>
```

The Unity Gateway CLI routes among models within the selected supported harness. Omnigent also selects across harnesses; the `omni claude` and `omni codex` examples explicitly choose a harness.

## Next steps

- [ug CLI reference](<coding_agent_ug_cli.md>)
- [Supported coding agents](<coding_agent_supported_agents.md>)
