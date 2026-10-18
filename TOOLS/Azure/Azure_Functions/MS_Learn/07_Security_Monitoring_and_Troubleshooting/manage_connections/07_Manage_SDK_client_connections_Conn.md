---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections/07_Manage_SDK_client_connections_Conn"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions - Manage SDK client connections - Connection limits in a Consumption plan

[← Manage SDK client connections - Reuse client instances](<06_Manage_SDK_client_connections_Reus.md>) · [Manage SDK client connections - Client code examples →](<08_Manage_SDK_client_connections_Clie.md>) · section 7/11 of [Configure connections to remote services in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Note**
> The hard connection limits described in this section apply only to the legacy [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>). The [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) doesn't run in the same sandbox environment and doesn't impose these limits. However, reusing clients is still recommended on all plans for optimal performance.

In the legacy Consumption plan, function apps run in a [sandbox environment](https://github.com/projectkudu/kudu/wiki/Azure-Web-App-sandbox) that limits the number of outbound connections to 600 active (1,200 total) per instance. When you reach this limit, the Functions host writes the following message to the logs: `Host thresholds exceeded: Connections`. For more information, see the [Functions service limits](<../../01_Overview_and_Resources/functions_scale/06_Service_limits.md#service-limits>).

This limit is per instance. When the [scale controller adds function app instances](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>) to handle more requests, each instance has an independent connection limit. That means there's no global connection limit, and you can have more than 600 active connections across all active instances.

When troubleshooting connection issues, make sure that Application Insights is enabled for your function app. Application Insights lets you view metrics for your function apps like executions. For more information, see [View telemetry in Application Insights](<../analyze_telemetry_data/02_View_telemetry_in_Application_Insi.md#view-telemetry-in-application-insights>).
