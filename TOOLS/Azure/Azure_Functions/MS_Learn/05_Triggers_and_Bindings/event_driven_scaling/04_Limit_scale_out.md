---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/event_driven_scaling/04_Limit_scale_out"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Event-driven scaling in Azure Functions - Limit scale-out

[← Understanding scaling behaviors](<03_Understanding_scaling_behaviors.md>) · [Scale-in behaviors →](<05_Scale_in_behaviors.md>) · section 4/7 of [Event-driven scaling in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how Azure Functions automatically scales your function apps based on event demand in the Flex Consumption, Premium, and Consumption hosting plans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling](https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You might decide to restrict the maximum number of instances an app can use for scale-out. This limitation is most common for cases where a downstream component like a database has limited throughput. For the maximum scale limits when running the various hosting plans, see [Scale limits](<../../01_Overview_and_Resources/functions_scale/04_Scale.md#scale>). 

> **Note**
> Setting a maximum instance count that's too low for your HTTP workload can increase latency or cause requests to be rejected when demand exceeds the available capacity. Load-test your app at its expected peak traffic before reducing the default maximum.

By default, apps running in a Flex Consumption plan have limit of `100` overall instances. Currently the lowest maximum instance count value is `1`, and the highest supported maximum instance count value is `1000`. When you use the [`az functionapp create`](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-create) command to create a function app in the Flex Consumption plan, use the `--maximum-instance-count` parameter to set this maximum instance count for of your app. 

The maximum instance count applies to on-demand instances in each [per-function scale group](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/03_Per_function_scaling.md#per-function-scaling>) (function group) rather than to the app's combined instances. [Always ready instances](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/04_Always_ready_instances.md#always-ready-instances>) aren't limited by the maximum instance count and don't count toward it.

While you can change the maximum instance count of Flex Consumption apps up to 1000, the quota limit for your apps is reached before reaching that number. Review [Regional subscription memory quotas](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/09_Regional_subscription_memory_quota.md#regional-subscription-memory-quotas>) for more details.

This example creates an app with a maximum instance count of `200`:

```azurecli
az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_ACCOUNT_NAME> --runtime <LANGUAGE_RUNTIME> --runtime-version <RUNTIME_VERSION> --flexconsumption-location <REGION> --maximum-instance-count 200
```

This example uses the [`az functionapp scale config set`](https://learn.microsoft.com/en-us/cli/azure/functionapp/scale/config#az-functionapp-scale-config-set) command to change the maximum instance count for an existing app to `150`:

```azurecli
az functionapp scale config set --resource-group <RESOURCE_GROUP> --name <APP_NAME> --maximum-instance-count 150
```

In a Consumption or Elastic Premium plan, you can specify a lower maximum limit for your app by modifying the value of the `functionAppScaleLimit` site configuration setting. The `functionAppScaleLimit` can be set to `0` or `null` for unrestricted, or a valid value between `1` and the app maximum.

**Azure CLI**

```azurecli
az resource update --resource-type Microsoft.Web/sites -g <RESOURCE_GROUP> -n <FUNCTION_APP-NAME>/config/web --set properties.functionAppScaleLimit=<SCALE_LIMIT>
```

**Azure PowerShell**

```azurepowershell
$resource = Get-AzResource -ResourceType Microsoft.Web/sites -ResourceGroupName <RESOURCE_GROUP> -Name <FUNCTION_APP-NAME>/config/web
$resource.Properties.functionAppScaleLimit = <SCALE_LIMIT>
$resource | Set-AzResource -Force
```

---

## Scale-out rate

In the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>), the platform also manages the *rate* at which it adds instances (the scale curve), separately from the [maximum instance count](#limit-scale-out). For how the scale curve works, throttling behavior, and best practices for high-rate scaling, see [Scale-out rate](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/05_Scale_out_rate.md#scale-out-rate>).

## Scale-out rate

In the Consumption and Premium plans, the scale controller manages the rate at which new instances are added. For HTTP triggers, new instances are allocated at most once per second. For non-HTTP triggers, new instances are allocated at most once every 30 seconds. Scaling is faster when running in a [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>).
