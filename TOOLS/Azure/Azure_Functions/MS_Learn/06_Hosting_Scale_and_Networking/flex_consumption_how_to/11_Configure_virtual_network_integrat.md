---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/11_Configure_virtual_network_integrat"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Configure virtual network integration - Troubleshoot network performance

[← Configure virtual network integration - Troubleshoot networking issues with Application Insights](<10_Configure_virtual_network_integrat.md>) · [Configure deployment settings →](<12_Configure_deployment_settings.md>) · section 11/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a Flex Consumption app integrates with a subnet smaller than the recommended size, you might experience performance degradation as the app scales. This problem can also happen if you integrate many apps with the same subnet when they scale out and have significant outbound traffic.

#### Symptoms of undersized subnets

Monitor for these symptoms, which indicate that outbound capacity rather than IP addresses is the limiting factor:

- Increased latency on outbound calls to dependencies
- Connection timeouts to external services
- These issues increase as the app scales up, not as a sudden outage

> **Important**
> Scale-out itself isn't blocked by subnet size. The app continues to add instances even if the subnet is undersized. Performance degradation occurs instead of a hard scale limit.

#### Monitoring and mitigation

- **Instrument Application Insights with outbound dependency latency metrics**: where this metric provides an early warning signal for undersized subnets.
- **Load-test at production scale before settling on subnet size** to validate that your subnet sizing can handle your expected workload.
- **Monitor with Azure Monitor**: Go to **Virtual Network** > **Subnet** in Azure Monitor to see IP allocation data via Azure Resource Graph and KQL queries.
- **Right-size your subnet** according to the guidance in the previous section. A `/27` minimum is strongly recommended; a `/26` is recommended for multiple apps.

> **Note**
> Use at least a `/27` subnet to ensure adequate platform stability. Subnets significantly smaller than `/27` might experience gateway creation problems with no explicit error message.
