---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/debug_agent/04_Debug_deployment_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug a custom code agent - Debug deployment issues

[← Debug configuration issues](<03_Debug_configuration_issues.md>) · [Debug runtime errors →](<05_Debug_runtime_errors.md>) · section 4/7 of [Debug a custom code agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to debug common issues when deploying agents on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Agents deployed to Apps

App already exists error

### App already exists error

If you see `Error: failed to create app - An app with the same name already exists`, you have two options:

**Option 1: Bind to existing app (recommended)**

```bash
# Get existing app configuration
databricks apps get <app-name> --output json

# Sync the configuration to your databricks.yml, then bind
databricks bundle deployment bind <bundle-name> <app-name> --auto-approve

# Deploy
databricks bundle deploy
databricks bundle run <bundle-name>
```

**Option 2: Delete and recreate**

```bash
databricks apps delete <app-name>
databricks bundle deploy
databricks bundle run <bundle-name>
```

App not updating after deployment

### App not updating after deploy

`databricks bundle deploy` only uploads files to the workspace. You must also run `databricks bundle run <bundle-name>` to restart the app with the new code.

Always deploy using both commands:

```bash
databricks bundle deploy && databricks bundle run <bundle-name>
```

View deployment status and logs

### View deployment status and logs

To check your app's deployment status:

```bash
databricks apps get <app-name>
```

To view app logs in real-time:

```bash
databricks apps logs <app-name> --follow
```

### Agents on Model Serving (legacy)

If you deployed your agent using [`agents.deploy()`](<../deploy_agent/_index.md>) to a Model Serving endpoint, review [Debugging guide for Model Serving](<../../15_Machine_learning/model_serving_debug/_index.md>) for deployment-specific issues.

To debug runtime issues such as slow or failing requests, see [Debug runtime errors](#runtime-errors).
