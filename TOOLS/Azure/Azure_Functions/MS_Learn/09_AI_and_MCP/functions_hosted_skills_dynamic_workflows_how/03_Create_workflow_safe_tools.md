---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_dynamic_workflows_how/03_Create_workflow_safe_tools"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and run dynamic workflows with Azure Functions hosted skills - Create workflow-safe tools

[← Enable workflows on the hosted skill](<02_Enable_workflows_on_the_hosted_ski.md>) · [Understand the workflow plan →](<04_Understand_the_workflow_plan.md>) · section 3/5 of [Create and run dynamic workflows with Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Enable dynamic workflows for Azure Functions hosted skills, create workflow-safe tools, run a workflow locally, and use the Durable Task Scheduler emulator.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dynamic workflows must only call tools that meet these requirements:

+ Run synchronously (not async).
+ Accept a single `dict` argument.
+ Return a JSON-serializable value.
+ Be [idempotent](<../../05_Triggers_and_Bindings/functions_idempotent.md>), because a worker failure can cause the tool to run more than once.

Mark a function as workflow-safe by decorating it with `@workflow_tool` and placing it in the `tools/` folder. If you also want the function available as a normal chat tool, add the `@tool` decorator alongside `@workflow_tool`.

The following example defines three workflow-safe tools. Two tools gather evidence, and one tool summarizes the results:

```python
from typing import Any

from azure_functions_agents import workflow_tool

@workflow_tool(description="Fetch recent log lines for a service.")
def fetch_logs(args: dict[str, Any]) -> dict[str, Any]:
    service = args["service"]
    return {
        "service": service,
        "lines": [
            f"[ERROR] {service}: upstream timeout",
            f"[WARN] {service}: latency above SLO",
        ],
        "errors": 1,
        "warnings": 1,
    }

@workflow_tool(description="Fetch recent service metrics.")
def fetch_metrics(args: dict[str, Any]) -> dict[str, Any]:
    service = args["service"]
    return {
        "service": service,
        "cpu_p99": 86.2,
        "latency_p99_ms": 1420,
        "saturation": "high",
    }

@workflow_tool(description="Summarize logs and metrics into an incident finding.")
def summarize_findings(args: dict[str, Any]) -> dict[str, Any]:
    logs = args["logs"]
    metrics = args["metrics"]
    return {
        "service": logs["service"],
        "likely_cause": "resource pressure is correlated with elevated latency",
        "evidence": [
            f"{logs['errors']} error log entries found",
            f"p99 latency is {metrics['latency_p99_ms']} ms",
        ],
        "recommended_action": "scale out the service and review recent dependency timeouts",
    }
```
