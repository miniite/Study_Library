---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_plan/01_Benefits"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Flex Consumption plan hosting - Benefits

[← overview](<_index.md>) · [Instance sizes →](<02_Instance_sizes.md>) · section 1/10 of [Azure Functions Flex Consumption plan hosting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Running your function code in the Azure Functions Flex Consumption plan provides virtual network integration, dynamic scale (to zero), and reduced cold starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Flex Consumption plan builds on the strengths of the serverless Consumption plan, which include dynamic scaling and execution-based billing. By using Flex Consumption, you also get these extra features:

+ **Reduced cold start times**: Enable [always-ready instances](#always-ready-instances) to achieve faster cold start times compared to the Consumption plan. 
+ **Virtual network support**: [Virtual network integration](#virtual-network-integration) enables your serverless app to run in a virtual network.
+ **TLS/SSL certificates and end-to-end TLS encryption**: Use [site-scoped certificates](<../flex_consumption_how_to/17_Configure_site_scoped_certificates.md#configure-site-scoped-certificates>) for custom domains and certificate-based application scenarios, and encrypt traffic between the platform front ends and the workers that run your functions. For more information, see [Configure end-to-end TLS encryption](<../flex_consumption_how_to/16_Set_site_update_strategy.md#configure-end-to-end-tls-encryption>).
+ **Per-function scaling**: Each function in your app [scales independently based on its workload](#per-function-scaling), potentially resulting in more efficient resource allocation.
+ **Improved concurrency handling**: Better handling of concurrent executions with configurable concurrency settings per function.
+ **Flexible memory configuration**: Flex Consumption offers multiple [instance sizes](#instance-sizes) size options, so you can optimize for your specific workload requirements.
+ **Azure Files storage mounts**: [Mount Azure Files shares](#mount-file-shares) directly to your function app so your code can access large binaries, ML models, and shared data without packaging them in your deployment.

This table helps you directly compare the features of Flex Consumption with the Consumption hosting plan:

| Feature | Flex Consumption | Consumption |
| ----- | ---- | ---- |
| Scale to zero| ✅ Yes | ✅ Yes   |
| Scale behavior | [Event driven](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>) (fast) | [Event driven](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>) |
| Virtual networks | ✅ Supported | ❌ Not supported | 
| Dedicated compute (mitigate cold starts) | ✅ Always ready instances (optional) | ❌ None | 
| Billing | Execution-time + always-ready instances | Execution-time only |
| Scale-out instances (max) | 1,000 | 200 |
| Azure Files storage mounts | ✅ Supported | ❌ Not supported |
| Windows support | ❌ Linux only | ✅ Yes |

For a complete comparison of the Flex Consumption plan against the Consumption plan and all other plan and hosting types, see [function scale and hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>).

> **Tip**
> If you're migrating from the Linux Consumption plan, see [Migrate Consumption plan apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/migration/migrate-plan-consumption-to-flex) for step-by-step migration instructions and important differences between the plans.

## Virtual network integration

Flex Consumption expands on the traditional benefits of the Consumption plan by adding support for [virtual network integration](<../functions_networking_options/_index.md>). When your apps run in a Flex Consumption plan, they can connect to other Azure services secured inside a virtual network. You still take advantage of serverless billing and scale, together with the scale and throughput benefits of the Flex Consumption plan. For more information, see [Configure virtual network integration](<../flex_consumption_how_to/05_Configure_virtual_network_integrat.md#configure-virtual-network-integration>).
