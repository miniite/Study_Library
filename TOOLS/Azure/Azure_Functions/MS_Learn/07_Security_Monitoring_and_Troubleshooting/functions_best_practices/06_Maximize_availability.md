---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_best_practices/06_Maximize_availability"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for reliable Azure Functions - Maximize availability

[← Consider concurrency](<05_Consider_concurrency.md>) · [Monitor effectively →](<07_Monitor_effectively.md>) · section 6/7 of [Best practices for reliable Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn best practices for designing, deploying, and maintaining efficient function code running in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices](https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Cold start is a key consideration for serverless architectures. For more information, see [Cold starts](<../../05_Triggers_and_Bindings/event_driven_scaling/02_Cold_start.md#cold-start>). If cold start is a concern for your scenario, see [Understanding serverless cold start](https://azure.microsoft.com/blog/understanding-serverless-cold-start/).

Both Flex Consumption and Premium plans are recommended for reducing cold starts while maintaining dynamic scale. Use the following guidance to reduce cold starts and improve availability in all hosting plans.

| Plan | Guidance |
|:--- |: --- |
| **Flex Consumption plan** | • [Use always ready instances to keep instances running](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/04_Always_ready_instances.md#always-ready-instances>)<br/>• [Set always ready instance counts](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/14_Set_always_ready_instance_counts.md#set-always-ready-instance-counts>) |
| **Premium plan** | • [Implement a Warmup trigger in your function app](<../../05_Triggers_and_Bindings/functions_bindings_warmup/_index.md>)<br/>• [Set the values for Always-Ready instances and Max Burst limit](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>)<br/>• [Use virtual network trigger support when using non-HTTP triggers on a virtual network](<../../05_Triggers_and_Bindings/functions_target_based_scaling/02_Customizing_target_based_scaling.md#premium-plan-with-runtime-scale-monitoring-enabled>)|
| **Dedicated plans** | • [Run on at least two instances with Azure App Service Health Check enabled](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/monitor-instances-health-check)<br/>• [Implement autoscaling](https://learn.microsoft.com/en-us/azure/architecture/best-practices/auto-scaling)|
| **Consumption plan** | • Review your use of Singleton patterns and the concurrency settings for bindings and triggers to avoid artificially placing limits on how your function app scales.<br/>• [Review the `functionAppScaleLimit` setting, which can limit scale-out](<../../05_Triggers_and_Bindings/event_driven_scaling/04_Limit_scale_out.md#limit-scale-out>)<br/>• Check for a Daily Usage Quota (GB-Sec) limit set during development and testing. Consider removing this limit in production environments. |
