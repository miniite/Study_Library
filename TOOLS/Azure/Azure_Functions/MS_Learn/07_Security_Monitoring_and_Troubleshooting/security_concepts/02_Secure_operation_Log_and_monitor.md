---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/security_concepts/02_Secure_operation_Log_and_monitor"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Securing Azure Functions - Secure operation - Log and monitor

[← Secure operation - Defender for Cloud](<01_Secure_operation_Defender_for_Clou.md>) · [Secure operation - Secure HTTP endpoints →](<03_Secure_operation_Secure_HTTP_endpo.md>) · section 2/20 of [Securing Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/20)** - Learn how to secure your Azure Functions code against common attacks by using best practices and built-in security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

One way to detect attacks is through activity monitoring and logging analytics. Functions integrates with Application Insights to collect log, performance, and error data for your function app. Application Insights automatically detects performance anomalies and includes powerful analytics tools to help you diagnose issues and understand how your functions are used. For more information, see [Monitor Azure Functions](<../functions_monitoring/_index.md>).

Functions also integrates with Azure Monitor Logs to enable you to consolidate function app logs with system events for easier analysis. You can use diagnostic settings to configure the streaming export of platform logs and metrics for your functions to the destination of your choice, such as a Logs Analytics workspace. For more information, see [Monitoring Azure Functions with Azure Monitor Logs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitor-log-analytics).

For enterprise-level threat detection and response automation, stream your logs and events to a Logs Analytics workspace. You can then connect Microsoft Sentinel to this workspace. For more information, see [What is Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/overview).  

For more security recommendations for observability, see the [Azure security baseline for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/security-baseline#logging-and-monitoring).
