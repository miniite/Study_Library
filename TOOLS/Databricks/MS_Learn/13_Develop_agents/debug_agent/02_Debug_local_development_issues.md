---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/debug_agent/02_Debug_local_development_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug a custom code agent - Debug local development issues

[← Author agents using best practices](<01_Author_agents_using_best_practices.md>) · [Debug configuration issues →](<03_Debug_configuration_issues.md>) · section 2/7 of [Debug a custom code agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to debug common issues when deploying agents on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Test your agent locally to identify issues before deployment.

Before you run your agent locally, verify that your environment is configured correctly:

1. **Check Databricks CLI version**: Run `databricks -v` to verify that you have version 0.283.0 or later.
2. **Verify CLI profiles**: Run `databricks auth profiles` to see the configured authentication profiles.
3. **Validate environment configuration**: Check that your `.env` file contains the required variables, especially `MLFLOW_TRACKING_URI`, which must use the format `databricks://PROFILE_NAME` to include your CLI profile.

### Common local development errors

| Error | Cause | Solution |
| --- | --- | --- |
| `The provided MLFLOW_EXPERIMENT_ID does not exist` | Wrong tracking URI format or experiment was deleted | Verify that `MLFLOW_TRACKING_URI` uses the `databricks://PROFILE_NAME` format with your CLI profile name |
| `Module not found` | Dependencies not installed | Run `uv sync` to install dependencies |
| `Port already in use` | Another process using the port | Use `--port` flag to specify a different port (e.g., `uv run start-app --port 8001`) |
| Authentication errors when running locally | The environment is not configured | Run the quickstart script or manually configure the `.env` file with your CLI profile |

### Test the agent locally

To test your agent before deployment:

1. Start the agent server locally:

   ```bash
   uv run start-app
   ```
2. In another terminal, send a test request:

   ```bash
   curl -X POST http://localhost:8000/invocations \
     -H "Content-Type: application/json" \
     -d '{"input": [{"role": "user", "content": "hello"}]}'
   ```
3. View MLflow traces in the Azure Databricks UI to verify your agent is logging traces correctly.
