---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/ip_addresses/01_Function_app_inbound_IP_address_Fu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# IP addresses in Azure Functions - Function app inbound IP address + Function app outbound IP addresses

[← overview](<_index.md>) · [Data center outbound IP addresses →](<02_Data_center_outbound_IP_addresses.md>) · section 1/4 of [IP addresses in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to find inbound and outbound IP addresses for function apps, and what causes them to change.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses](https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Function app inbound IP address

Each function app starts out by using a single inbound IP address. When a function app runs in a Consumption or Premium plan, more inbound IP addresses might be added as event-driven scale-out occurs. To find the inbound IP address or addresses being used by your app, use the `nslookup` utility from your local computer, as in the following example:

```command
nslookup <APP_NAME>.azurewebsites.net
```

In this example, replace `<APP_NAME>` with your function app name. If your app uses a [custom domain name](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-web-tutorial-custom-domain), use `nslookup` for that custom domain name instead.

Each function app has a set of available outbound IP addresses. Any outbound connection from a function, such as to a back-end database, uses one of the available outbound IP addresses as the origin IP address. You can't know beforehand which IP address a given connection uses. For this reason, your back-end service must open its firewall to all of the function app's outbound IP addresses.

> **Tip**
> For some platform-level features such as [Key Vault references](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references), the origin IP might not be one of the outbound IPs, and you shouldn't configure the target resource to rely on these specific addresses. We recommend that the app instead uses a virtual network integration, because the platform routes traffic to the target resource through that network.

To find the outbound IP addresses available to a function app:

**Azure portal**

1. Sign in to the [Azure portal](https://portal.azure.com) and navigate to the [Resource Explorer](https://portal.azure.com/#view/Microsoft_Azure_Resources/ResourceExplorer.ReactView).
1. In the resource tree, expand your subscription > resource group, and then select your function app under **Microsoft.Web** > **sites**.
1. In the JSON displayed in the right pane, find the `outboundIpAddresses` and `possibleOutboundIpAddresses` properties.

**Azure CLI**

```azurecli-interactive
az functionapp show --resource-group <GROUP_NAME> --name <APP_NAME> --query outboundIpAddresses --output tsv
az functionapp show --resource-group <GROUP_NAME> --name <APP_NAME> --query possibleOutboundIpAddresses --output tsv
```

**Azure PowerShell**

```azurepowershell-interactive
$functionApp = Get-AzFunctionApp -ResourceGroupName <GROUP_NAME> -Name <APP_NAME>
$functionApp.OutboundIPAddress
$functionApp.PossibleOutboundIPAddress
```

---

The set of `outboundIpAddresses` is currently available to the function app. The set of `possibleOutboundIpAddresses` includes IP addresses that are available only if the function app [scales to other pricing tiers](#outbound-ip-address-changes).

> **Note**
> When a function app that runs on the [Consumption plan](<../consumption_plan.md>) or the [Premium plan](<../functions_premium_plan/_index.md>) is scaled, a new range of outbound IP addresses might be assigned. When running on either of these plans, you can't rely on the reported outbound IP addresses to create a definitive allowlist. To be able to include all potential outbound addresses used during dynamic scaling, you need to add the entire data center to your allowlist.
