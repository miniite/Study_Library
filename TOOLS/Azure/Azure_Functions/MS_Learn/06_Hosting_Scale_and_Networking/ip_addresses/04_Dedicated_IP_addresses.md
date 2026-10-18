---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/ip_addresses/04_Dedicated_IP_addresses"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# IP addresses in Azure Functions - Dedicated IP addresses

[← Outbound IP address changes](<03_Outbound_IP_address_changes.md>) · [overview ↑](<_index.md>) · section 4/4 of [IP addresses in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to find inbound and outbound IP addresses for function apps, and what causes them to change.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses](https://learn.microsoft.com/en-us/azure/azure-functions/ip-addresses); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are several strategies to explore when your function app requires static, dedicated IP addresses. 

### Virtual network NAT gateway for outbound static IP

You can control the IP address of outbound traffic from your functions by using a virtual network NAT gateway to direct traffic through a static public IP address. You can use this topology when running in a [Premium plan](<../functions_premium_plan/_index.md>) or in a [Dedicated hosting plan](<../dedicated_plan.md>). To learn more, see [Tutorial: Control Azure Functions outbound IP with an Azure virtual network NAT gateway](<../../03_Tutorials/functions_how_to_use_nat_gateway/_index.md>).

### App Service Environments

For full control over the IP addresses, both inbound and outbound, we recommend [App Service Environments](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/environment/intro) (the [Isolated tier](https://azure.microsoft.com/pricing/details/app-service/) of App Service plans). For more information, see [App Service Environment overview](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/environment/overview).

To find out if your function app runs in an App Service Environment:

**Azure portal**

1. Sign in to the [Azure portal](https://portal.azure.com).
1. Navigate to the function app.
1. Select the **Overview** tab.
1. The App Service plan tier appears under **App Service plan/pricing tier**. The App Service Environment pricing tier is **Isolated**.

**Azure CLI**

```azurecli-interactive
az resource show --resource-group <GROUP_NAME> --name <APP_NAME> --resource-type Microsoft.Web/sites --query properties.sku --output tsv
```

**Azure PowerShell**

```azurepowershell-interactive
$functionApp = Get-AzResource -ResourceGroupName <GROUP_NAME> -ResourceName <APP_NAME> -ResourceType Microsoft.Web/sites 
$functionApp.Properties.sku
```

---

The App Service Environment `sku` is `Isolated`.

## Next steps

A common cause of IP changes is function app scale changes. [Learn more about function app scaling](<../../01_Overview_and_Resources/functions_scale/_index.md>).
