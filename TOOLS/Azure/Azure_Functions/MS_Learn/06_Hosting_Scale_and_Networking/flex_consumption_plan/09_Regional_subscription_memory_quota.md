---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_plan/09_Regional_subscription_memory_quota"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Flex Consumption plan hosting - Regional subscription memory quotas

[← Billing](<08_Billing.md>) · [Considerations →](<10_Considerations.md>) · section 9/10 of [Azure Functions Flex Consumption plan hosting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Running your function code in the Azure Functions Flex Consumption plan provides virtual network integration, dynamic scale (to zero), and reduced cold starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All Flex Consumption apps in a subscription and region share a compute quota, like a shared bucket of resources. This quota applies only to Flex Consumption apps. Other hosting plans (Consumption, Premium, and Dedicated) don't count against it. The quota limits how much total compute your Flex Consumption apps can use at the same time. If your apps try to exceed the quota, some executions and deployments might be delayed or fail, and scaling is throttled. However, you can still create new apps.

### Default quota

The default regional quota for all Flex Consumption app instances combined is **250 cores** (equivalent to **512,000 MB**). Azure Free Trial and Azure for Students subscriptions have a default regional quota of **15 cores** (equivalent to **30,720 MB**). You can use any combination of instance sizes and counts, as long as the total cores stay under the applicable quota.

To calculate the cores used, multiply the cores per instance by the number of instances:

| Instance size | Cores per instance | Formula          |
|---------------|--------------------|------------------|
| 512 MB        | 0.25               | instances × 0.25 |
| 2,048 MB      | 1                  | instances × 1    |
| 4,096 MB      | 2                  | instances × 2    |

### Quota examples

Each of these scenarios reaches the standard 250-core quota. Because Azure Free Trial and Azure for Students subscriptions have a 15-core default quota, these examples don't apply to them. When the quota is reached, apps in the region stop scaling:

| Scenario                                                                | Calculation           | Total cores |
| ----------------------------------------------------------------------- | --------------------- | ----------- |
| One 512-MB app at 1,000 instances                                       | 1,000 × 0.25          | 250         |
| Two 512-MB apps at 250 and 750 instances                                | (250 + 750) × 0.25    | 250         |
| One 2,048-MB app at 250 instances                                       | 250 × 1               | 250         |
| Two 2,048-MB apps at 100 and 150 instances                              | (100 + 150) × 1       | 250         |
| One 4,096-MB app at 125 instances                                       | 125 × 2               | 250         |
| One 4,096-MB app at 100 instances + one 2,048-MB app at 50 instances    | (100 × 2) + (50 × 1)  | 250         |

### Important notes

+ Flex Consumption rapidly scales based on [concurrency](#concurrency) settings, so apps frequently acquire and release cores from the quota as demand changes.
+ Flex Consumption apps that scale to zero, or instances marked to scale in and delete, don't count against the quota.
+ Always ready instances count against quota.
+ The Azure portal provides a **Flex Consumption Quota tool**. Open any Flex Consumption app in your subscription, select **Diagnose and solve problems**, search for `Flex Consumption Quota`, and then choose a region. The tool displays recommendations, current quota information, and historical usage views.
+ You can increase this quota pending capacity review, such as from 250 cores to 1,000 cores or more. To request a larger quota, create a support ticket or contact your Microsoft account team.

## Deprecated properties and settings

In the Flex Consumption plan, many standard application settings and site configuration properties are deprecated or moved. Don't use these settings when you automate function app resource creation. For more information, see [Flex Consumption plan deprecations](<../../11_Reference/functions_app_settings/30_Flex_Consumption_plan_deprecations.md#flex-consumption-plan-deprecations>).
