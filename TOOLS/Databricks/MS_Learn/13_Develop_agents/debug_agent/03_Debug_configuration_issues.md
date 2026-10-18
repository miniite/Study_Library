---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/debug_agent/03_Debug_configuration_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug a custom code agent - Debug configuration issues

[← Debug local development issues](<02_Debug_local_development_issues.md>) · [Debug deployment issues →](<04_Debug_deployment_issues.md>) · section 3/7 of [Debug a custom code agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to debug common issues when deploying agents on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configuration errors in `databricks.yml` and `app.yaml` are common sources of deployment failures.

### Validate the Declarative Automation Bundles configuration

Validate the Declarative Automation Bundles configuration before deploying the app:

```bash
databricks bundle validate
```

This command checks your configuration for:

- YAML syntax errors
- Missing required fields
- Not valid resource references
- Permission configuration issues

### Common configuration mismatches

| Configuration point | Rule | How to debug |
| --- | --- | --- |
| `valueFrom` references in `app.yaml` | Must exactly match a resource `name` in `databricks.yml` | Search for the exact string in both files to verify they match |
| App name | Must start with the `agent-` prefix (e.g., `agent-data-analyst`) | Check the `name` field under `resources.apps` in `databricks.yml` |
| Genie Agent ID | Must be the 32-character hex string from the Genie URL | Extract from the URL path: `https://workspace.cloud.databricks.com/genie/rooms/{SPACE_ID}` |
| Unity Catalog function reference | Must use format `catalog.schema.function_name` | Verify the function exists using `databricks unity-catalog functions list` |
| Lakebase instance reference | Must use `value` (not `valueFrom`) in the `app.yaml` file | The instance name is a literal string, not a resource reference |
