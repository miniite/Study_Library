---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/ip_addresses/03_Outbound_IP_address_changes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# IP addresses in Azure Functions - Outbound IP address changes

[← Data center outbound IP addresses](<02_Data_center_outbound_IP_addresses.md>) · [Dedicated IP addresses →](<04_Dedicated_IP_addresses.md>) · section 3/4 of [IP addresses in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to find inbound and outbound IP addresses for function apps, and what causes them to change.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses](https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The relative stability of the outbound IP address depends on the hosting plan.  

### Consumption and Premium plans

Because of autoscaling behaviors, the outbound IP can change at any time when running on a [Consumption plan](<../consumption_plan.md>) or in a [Premium plan](<../functions_premium_plan/_index.md>).

If you need to control the outbound IP address of your function app, such as when you need to add it to an allowlist, consider implementing a [virtual network NAT gateway](#virtual-network-nat-gateway-for-outbound-static-ip) while running in a Premium hosting plan. You can also do this by running in a Dedicated (App Service) plan.

### Dedicated plans

When a function app runs on Dedicated (App Service) plans, the set of available outbound IP addresses for a function app might change when you:

- Take any action that can change the inbound IP address.
- Change your Dedicated (App Service) plan pricing tier. The list of all possible outbound IP addresses your app can use, for all pricing tiers, is in the `possibleOutboundIPAddresses` property. See [Find outbound IPs](#find-outbound-ip-addresses).

#### Forcing an outbound IP address change

Use the following procedure to deliberately force an outbound IP address change in a Dedicated (App Service) plan:

1. Scale your App Service plan up or down between Standard and Premium v2 pricing tiers.

1. Wait 10 minutes.

1. Scale back to where you started.

## IP address restrictions

You can configure a list of IP addresses that you want to allow or deny access to a function app. For more information, see [Azure App Service access restrictions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-ip-restrictions).
