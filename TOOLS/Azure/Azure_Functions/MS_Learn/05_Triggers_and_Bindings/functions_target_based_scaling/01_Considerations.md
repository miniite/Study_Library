---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_target_based_scaling/01_Considerations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-target-based-scaling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Target-based scaling - Considerations

[← overview](<_index.md>) · [Customizing target-based scaling →](<02_Customizing_target_based_scaling.md>) · section 1/9 of [Target-based scaling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Explains target-based scaling behaviors of Consumption plan and Premium plan function apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-target-based-scaling](https://learn.microsoft.com/en-us/azure/azure-functions/functions-target-based-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following considerations apply when using target-based scaling:

+ Target-based scaling is enabled by default for function apps on the [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>), [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>), and [Elastic Premium plans](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>). Event-driven scaling isn't supported when running on [Dedicated (App Service) plans](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>). 
+ Target-based scaling is enabled by default starting with version 4.19.0 of the Functions runtime.
+ When you use target-based scaling, scale limits are still honored. For more information, see [Limit scale out](<../event_driven_scaling/04_Limit_scale_out.md#limit-scale-out>).
+ To achieve the most accurate scaling based on metrics, use only one target-based triggered function per function app. You should also consider running in a Flex Consumption plan, which offers [per-function scaling](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/03_Per_function_scaling.md#per-function-scaling>).
+ When multiple functions in the same function app are all requesting to scale out at the same time, a sum across those functions is used to determine the change in desired instances. Functions requesting to scale out override functions requesting to scale in.
+ When there are scale-in requests without any scale-out requests, the max scale in value is used.

## Opting out

Target-based scaling is enabled by default for function apps hosted on a Consumption plan or on a Premium plans. To disable target-based scaling and fall back to incremental scaling, add the following app setting to your function app:

|          App Setting          | Value |
| ----------------------------- | ----- |
|`TARGET_BASED_SCALING_ENABLED` |   0   |
