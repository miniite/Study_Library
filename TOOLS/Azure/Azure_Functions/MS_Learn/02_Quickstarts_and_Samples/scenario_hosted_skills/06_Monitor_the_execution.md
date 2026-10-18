---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_hosted_skills/06_Monitor_the_execution"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build an event-driven AI app with Azure Functions hosted skills - Monitor the execution

[← Use the debug chat UI](<05_Use_the_debug_chat_UI.md>) · [overview ↑](<_index.md>) · section 6/6 of [Quickstart: Build an event-driven AI app with Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to create and deploy an event-driven AI app that uses a model deployment, sandboxed execution, and optional MCP tools from a Microsoft 365 Outlook connector with Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Return to the **Logs** pane in **Code + Test** for the timer-triggered function. The logs show function execution and runtime messages. Depending on the runtime log level, you might also see model and tool activity.

You can also use Application Insights to review the execution after telemetry is ingested:

1. In the function app left menu, select **Application Insights**.

1. Open the associated Application Insights resource.

1. Use **Transaction search** or **Logs** to find the execution that started when you manually ran the function.

The run is complete when the logs show that the function execution finished successfully. If email delivery is enabled and the Microsoft 365 Outlook connection is authorized, check the recipient inbox for the Microsoft blog digest. Otherwise, review the final response in the function logs or Application Insights.

## Clean up resources

When you're done, use this command to delete the function app and related resources from Azure:

```console
azd down
```

## Related content

+ [Azure Functions hosted skills](<../../09_AI_and_MCP/functions_hosted_skills/_index.md>)
+ [Build and test a hosted skill with the Azure Functions hosted skills canvas](<../../09_AI_and_MCP/functions_hosted_skills_canvas.md>)
+ [Azure Functions hosted skills reference](<../../09_AI_and_MCP/functions_hosted_skills_reference/_index.md>)
+ [Use AI tools and models in Azure Functions](<../../01_Overview_and_Resources/functions_create_ai_enabled_apps/_index.md>)
+ [Manually run a non HTTP-triggered function](<../../04_Languages_and_Development/functions_manually_run_non_http.md>)
+ [Monitor Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/monitor_functions.md>)
