---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_runtime"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-runtime"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent Runtime

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-runtime)

<!-- explainer:start -->
> **From Microsoft Learn** - Agent Runtime runs Agent Bricks agents on Databricks Apps, with an authenticated endpoint, agent identity, durable runs, and scaling to 5 instances.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-runtime](https://learn.microsoft.com/en-us/azure/databricks/agents/deploy/agent-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent Runtime runs your agent on Azure Databricks-hosted serverless compute. It runs your agent server, such as [`DurableAgentServer`](<agent_server/_index.md>), on Databricks Apps, so you deploy code instead of provisioning servers. To learn how Agent Runtime fits with your framework and agent server, see [Deploy agents on Azure Databricks](<deploy.md>).

## What Agent Runtime provides

- **A stable, authenticated endpoint**: Each deployment is an app named `agent-bricks-<name>` with its own URL. Clients authenticate with a Azure Databricks OAuth token. See [Query agents deployed on Azure Databricks](<query_llms/_index.md>).
- **Agent identity**: The agent runs as the app's service principal. See [Agent identity](#identity).
- **Durable execution**: For agents that use `DurableAgentServer`, deployment provisions a Runtime Store so that run state survives worker restarts and interrupted runs can recover.
- **Tracing**: Deployment configures MLflow tracing to the experiment that the project binds. See [Tracing overview](<overview.md>).
- **Scaling**: Run an agent on 1 to 5 instances. See [Horizontal scaling for Databricks apps](<../19_Apps/horizontal_scaling.md>).

## Agent identity

An agent's identity is the service principal of the app that it's deployed to. The agent uses this identity to call Azure Databricks APIs and to run tools that you add with `--auth app`.

- When you deploy, `agentbricks deploy` grants the service principal access to the memory, session, and run state stores that the agent uses.
- To give the agent access to other data and resources, grant the app's service principal the permissions it needs, as you would for any app. See [Configure authorization in a Databricks app](<../19_Apps/auth/_index.md>).
- Tools that use `auth = "user"` run with the permissions of the user who sent the request instead of the service principal. See [Request-user authorization](<agent_server/_index.md>).

## Deploy an agent

Deploy an agent project with the [Agent Bricks CLI](<agent_bricks_cli/_index.md>):

```bash
agentbricks --profile <profile> deploy my-agent
```

`agentbricks deploy` does the following:

1. Creates or reuses the memory and session stores declared in `agent.toml`, and grants the app's service principal access to them.
2. For agents that use `DurableAgentServer`, creates or reuses the deployment's Runtime Store.
3. Configures tracing.
4. Deploys the app.

To run the agent on more than one instance, pass `--instances`:

```bash
agentbricks --profile <profile> deploy my-agent --instances 2
```

When an agent runs on more than one instance, clients can send the session ID in an `X-Routing-Key` header to route all requests in a session to the same instance.

## Manage deployments

| Command | Description |
| --- | --- |
| `agentbricks deployments list` | List your agent deployments. |
| `agentbricks deployments get <app-name>` | Show a deployment's URL, status, and description. |
| `agentbricks deployments logs <app-name>` | Show a deployment's logs. |
| `agentbricks deployments start <app-name>` and `agentbricks deployments stop <app-name>` | Start or stop a deployment. |
| `agentbricks deployments delete <app-name>` | Delete a deployment. |

Because each deployment is an app, you can also view and monitor it in Databricks Apps. See [Logging and Monitoring for Databricks Apps](<../19_Apps/monitor/_index.md>).

## Limitations

You can't change the agent server of an existing deployment. To switch servers, create a new project with the `agentbricks init --server` option that you want, and deploy it under a new name.

## Additional resources

- [Agent Server](<agent_server/_index.md>)
- [Query agents deployed on Azure Databricks](<query_llms/_index.md>)
- [Databricks Apps](<../19_Apps/databricks_apps.md>)
