---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/debug_agent/05_Debug_runtime_errors"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug a custom code agent - Debug runtime errors

[← Debug deployment issues](<04_Debug_deployment_issues.md>) · [Debug authentication errors →](<06_Debug_authentication_errors.md>) · section 5/7 of [Debug a custom code agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to debug common issues when deploying agents on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Agents deployed to Apps

Use app logs and request testing to identify issues with your deployed agent.

### Analyze app logs

View real-time logs from your deployed app:

```bash
databricks apps logs <app-name> --follow
```

Look for:

- Stack traces indicating code errors
- Permission denied messages for resources
- Connection errors to external services
- Timeout messages

### Common runtime errors

| **Error** | **Cause** | **Solution** |
| --- | --- | --- |
| 302 redirect when querying app | Using Personal Access Token instead of OAuth | Get an OAuth token with `databricks auth token` |
| Agent not using available tools | Tools not returned from MCP client | Verify the MCP server URL is correct and the resource has proper permissions in `databricks.yml` |
| Streaming response breaks mid-response | Connection timeout | Increase the `CHAT_PROXY_TIMEOUT_SECONDS` environment variable in `app.yaml` |
| Agent returning "Memory not available" | Missing `user_id` in request | Pass `custom_inputs.user_id` in the request payload |
| Empty or error responses despite 200 status | Error occurred within streamed response | Check the actual stream content and app logs, not just the HTTP status code |

### Agents on Model Serving (legacy)

Use inference tables and MLflow traces to identify issues with agents deployed to Model Serving endpoints.

### Identify problematic requests

If you enabled [MLflow trace autologging](<../automatic_tracing/_index.md>) while authoring your agent, traces are automatically logged in inference tables. Use these traces to identify agent components that are slow or failing.

1. In your workspace, go to the **Serving** tab and select your deployment name.
2. In the **Inference tables** section, find the inference table's fully-qualified name. For example, `my-catalog.my-schema.my-table`.
3. Run the following in a Databricks notebook:

   ```python
   %sql
   SELECT * FROM my-catalog.my-schema.my-table
   ```
4. Inspect the **Response** column for detailed trace information.
5. Filter on `request_time`, `databricks_request_id` or `status_code` to narrow down results.

   ```python
   %sql
   SELECT * FROM my-catalog.my-schema.my-table
   WHERE status_code != 200
   ```

### Analyze root cause issues

After identifying failing or slow requests, use the [mlflow.models.validate\_serving\_input](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.models.html#mlflow.models.validate_serving_input) API to invoke your agent against the failed input request. View the resulting trace and perform root cause analysis on the failed response.

For a faster development loop, update your agent code directly and iterate by invoking your agent against the failed input example.
