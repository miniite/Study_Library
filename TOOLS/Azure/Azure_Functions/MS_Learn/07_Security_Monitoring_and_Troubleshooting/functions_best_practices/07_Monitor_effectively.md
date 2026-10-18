---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_best_practices/07_Monitor_effectively"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for reliable Azure Functions - Monitor effectively

[← Maximize availability](<06_Maximize_availability.md>) · [overview ↑](<_index.md>) · section 7/7 of [Best practices for reliable Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn best practices for designing, deploying, and maintaining efficient function code running in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices](https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions offers built-in integration with Azure Application Insights to monitor your function execution and traces written from your code. For more information, see [Monitor executions in Azure Functions](<../functions_monitoring/_index.md>). Azure Monitor also provides facilities for monitoring the health of the function app itself. For more information, see [Monitor Azure Functions](<../monitor_functions.md>).

When using Application Insights integration to monitor your functions, review the [Application Insights logs](<../analyze_telemetry_data/_index.md>). If data you expect to find is missing, consider adjusting the sampling settings to better capture your monitoring scenario. Use the `excludedTypes` setting to exclude certain types from sampling, such as `Request` or `Exception`. For more information, see [Configure sampling](<../configure_monitoring/04_Configure_sampling.md#configure-sampling>).

Azure Functions also allows you to [send system-generated and user-generated logs to Azure Monitor Logs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitor-log-analytics). Integration with Azure Monitor Logs is currently in preview.

## Build in redundancy

Your business needs might require that your functions always be available, even during a data center outage. To learn how to use a multiregional approach to keep your critical functions always running, see [Reliability in Azure Functions](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions).

## Next steps

[Manage your function app](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>)
