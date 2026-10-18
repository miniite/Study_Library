---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent/09_Step_8_Deploy_the_agent_to_Databri"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run agents on Databricks Apps using the legacy agent server - Step 8. Deploy the agent to Databricks Apps

[← Step 6. Configure authentication](<08_Step_6_Configure_authentication.md>) · [overview ↑](<_index.md>) · section 9/9 of [Run agents on Databricks Apps using the legacy agent server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Deploy an agent to Databricks Apps with the legacy MLflow AgentServer, and see how it compares to the Agent Bricks CLI, DurableAgentServer, and Agent Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After configuring authentication, deploy your agent to Azure Databricks. The agent templates use [Databricks Asset Bundles (DABs)](<../../23_Developers/bundles_ac2b9f.md>) for deployment. The `databricks.yml` file in the template defines the app configuration and resource permissions. Ensure you have the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/tutorial) installed and configured.

Note

For your app to appear in the **Agents** list in the workspace, its name must start with the `agent-` prefix (for example, `agent-openai-agents-sdk`). Set this in the `name` field under `resources.apps` in `databricks.yml`. The [agent templates](https://github.com/databricks/app-templates) already follow this convention, so apps created from a template appear automatically.

Note

If you created your app through the Workspace UI in Step 1, run `databricks bundle deployment bind agent_openai_agents_sdk <app-name> --auto-approve` before deploying to bind the existing app to your bundle. Otherwise, `databricks bundle deploy` fails with "An app with the same name already exists".

1. Validate the bundle configuration to catch errors before deploying:

   ```bash
   databricks bundle validate
   ```
2. Deploy the bundle. This uploads your code and configures resources (MLflow experiment, serving endpoints, and so on) defined in `databricks.yml`:

   ```bash
   databricks bundle deploy
   ```
3. Start or restart the app:

   ```bash
   databricks bundle run agent_openai_agents_sdk
   ```

   Note

   `bundle deploy` only uploads files and configures resources. `bundle run` is required to start or restart the app with the new code.

For future updates, run `databricks bundle deploy` and then `databricks bundle run agent_openai_agents_sdk` to redeploy.

## Step 9. Query the deployed agent

The following example uses a quick `curl` request with an OAuth token. Personal access tokens (PATs) are not supported for Databricks Apps.

For the full list of query methods, including the Databricks OpenAI Client and REST API, see [Query an agent that uses the legacy MLflow `AgentServer`](<../query_llms/_index.md>).

Generate an OAuth token using the Databricks CLI:

```bash
databricks auth login --host <https://host.databricks.com>
databricks auth token
```

Use the token to query the agent:

```bash
curl -X POST <app-url.databricksapps.com>/responses \
   -H "Authorization: Bearer <oauth token>" \
   -H "Content-Type: application/json" \
   -d '{ "input": [{ "role": "user", "content": "hi" }], "stream": true }'
```

## Understand model signatures to ensure compatibility with Azure Databricks features

Azure Databricks uses [MLflow Model Signatures](https://mlflow.org/docs/latest/model/signatures.html) to define agents' input and output schema. Product features like the AI Playground assume that your agent has one of a set of supported model signatures.

If you follow the recommended approach to authoring agents using the ResponsesAgent interface, MLflow will automatically infer a signature for your agent that is compatible with Azure Databricks product features.

## Limitations

- Only medium and large compute sizes are supported. See [Configure compute resources for a Databricks app](<../../19_Apps/compute_size.md>).
- The [MLflow Review App Chat UI](<../live_app_testing.md>) does not currently support agents deployed on Databricks Apps. To evaluate existing traces, use [labeling sessions](<../label_existing_traces/_index.md>), which work regardless of deployment method. Databricks is building review and feedback support directly into the [chatbot template](<../chat_app.md>).

## Next steps

Once your agent works in development, take it to production. See [Productionize your Databricks Apps agent](<../productionize_agent.md>) for the recommended sequence: CI/CD, load testing, then Unity Gateway.
