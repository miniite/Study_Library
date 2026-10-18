---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_plan"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Flex Consumption plan hosting

**Learn page, split into 10 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)

<!-- explainer:start -->
> **From Microsoft Learn** - Running your function code in the Azure Functions Flex Consumption plan provides virtual network integration, dynamic scale (to zero), and reduced cold starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Flex Consumption is a Linux-based Azure Functions hosting plan that builds on the Consumption _pay for what you use_ serverless billing model. It gives you more flexibility and customizability by introducing private networking, instance memory size selection, and fast or large scale-out features while still using a <em>serverless</em> model. Flex Consumption is the recommended serverless hosting plan for Azure Functions.

You can review end-to-end samples that feature the Flex Consumption plan in the [Flex Consumption plan samples repository](https://github.com/Azure-Samples/azure-functions-flex-consumption-samples).

## Sections (read in order)

1. [Benefits](<01_Benefits.md>)
2. [Instance sizes](<02_Instance_sizes.md>)
3. [Per-function scaling](<03_Per_function_scaling.md>)
4. [Always ready instances](<04_Always_ready_instances.md>)
5. [Scale-out rate](<05_Scale_out_rate.md>)
6. [Mount file shares](<06_Mount_file_shares.md>)
7. [Deployment](<07_Deployment.md>)
8. [Billing](<08_Billing.md>)
9. [Regional subscription memory quotas](<09_Regional_subscription_memory_quota.md>)
10. [Considerations](<10_Considerations.md>)
