---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_rollout"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-rollout"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Roll out coding agents

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-rollout)

<!-- explainer:start -->
> **From Microsoft Learn** - Deploy and centrally manage coding-agent configuration across teams with the Unity Gateway CLI and device management (MDM).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-rollout](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-rollout); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use device management (MDM) and the Unity Gateway CLI to distribute your team's coding agent setup. Admins publish the configuration once, and developers use their familiar agents with the configured models, MCP servers, and skills.

## Prerequisites

- [Set up model capacity](<coding_agent_bring_your_own_providers.md>) and grant your team access to the models they need.
- [Configure coding agents centrally](<coding_agent_configure_govern.md>) for your team.
- Choose the [agents and surfaces](<coding_agent_supported_agents.md>) your team will use.
- Test the setup on a small group of devices before expanding the rollout.

## Roll out with MDM

### 1. Prepare the rollout automation

Your deployment automation needs:

- The URL of a Azure Databricks workspace with Unity Gateway enabled and a published coding agent configuration.
- A dedicated Azure Databricks service principal with an [OAuth secret](<../23_Developers/oauth_m2m/_index.md>) (a client ID and secret) for machine-to-machine (M2M) authentication. Grant it access to the published models, MCP servers, skills, and other securables, including the required Unity Catalog privileges. See [Grant access to models, MCP servers, and skills](<coding_agent_bring_your_own_providers.md#grant-access>).
- An MDM workflow that securely delivers the workspace URL and the service principal's client ID and secret before handoff.

Configure the automation to:

1. Install `ug`, its prerequisites, and the enabled agent CLIs.
2. Generate a short-lived M2M OAuth token from the service principal's client ID and secret, and provide it to `ug` through the `DATABRICKS_BEARER_COMMAND` environment variable. `ug` requests a fresh token on demand, so no long-lived credential is written to the machine.
3. Run `ug configure --workspace <workspace-url>` noninteractively to apply the published models, MCP servers, and skills. `ug configure` persists the workspace and model lists only, not a token.
4. Confirm that developers can run `ug` with the configured agent settings, MCP servers, and skills from their terminal session.

### 2. Roll out to developer machines

Use your company's MDM to install and configure the software and agent settings before handing each machine to the developer. The service-principal token is only a provisioning credential and is never stored on the machine. After handoff, developers authenticate with their own OAuth tokens when they run `ug` from their normal terminal session, so coding agent activity is attributed to the individual developer, not the service principal. No installation or additional configuration is required.

Before handoff, [verify the rollout](#verify-the-rollout) on a pilot device.

### 3. Maintain credentials and configuration

Rotate the service principal's OAuth secret according to your security policy, and update the secret in your MDM configuration so new provisioning runs use it. Because the provisioning token is short-lived and never stored on developer machines, there is no per-device credential to revoke. If the secret is compromised, rotate it immediately and revoke the old secret.

Publish configuration updates in the workspace. Use the deployment automation to run `ug configure` and sync managed MCP servers and skills. See [Sync configuration updates](<coding_agent_configure_govern.md#apply-the-configuration>).

## Offer self-service setup

For developers outside your MDM rollout, share the workspace URL and the [coding agent quickstart](<coding_agent_quickstart.md>). Developers follow the quickstart to install `ug`, apply the workspace configuration, and launch their agent.

## Verify the rollout

On a pilot device, use the developer's operating-system account and check that:

- The agent opens and responds using a configured model.
- The configured MCP servers and skills are available, and the developer can use them.
- Requests appear in Unity Gateway usage tracking, and traces appear if tracing is enabled. See [Monitor coding agent activity](<coding_agent_observability.md>).

Repeat these checks after changing the deployment package or published configuration.
