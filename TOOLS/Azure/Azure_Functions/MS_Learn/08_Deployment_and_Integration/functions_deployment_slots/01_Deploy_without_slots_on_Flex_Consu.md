---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_slots/01_Deploy_without_slots_on_Flex_Consu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions deployment slots - Deploy without slots on Flex Consumption + Deploy with revisions on Azure Container Apps

[← overview](<_index.md>) · [Why use slots? →](<02_Why_use_slots.md>) · section 1/8 of [Azure Functions deployment slots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Use Azure Functions deployment slots to test changes in staging, swap them into production with minimal downtime, and roll back by using the portal or Azure CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Deploy without slots on Flex Consumption

The Flex Consumption plan doesn't support deployment slots. For controlled releases and zero-downtime deployments, use [rolling updates as the site update strategy](<../flex_consumption_site_updates/_index.md>).

Azure Functions on Azure Container Apps doesn't use deployment slots. Use [revisions](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/revisions) to manage and direct traffic between versions of your function app.

On the Consumption, Premium, and Dedicated plans, deployment slots behave as follows:

- During the routing switch, new function trigger invocations are routed to the swapped slot without requiring an explicit application restart.
- Slot swaps don't guarantee zero downtime. Currently executing functions can be terminated and degraded availability can occur on scaled apps during slot swap operations. To learn how to write stateless and defensive functions, see [Improve the performance and reliability of Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/performance_reliability/03_Write_functions_to_be_stateless.md#write-functions-to-be-stateless>). If zero-downtime deployments are a requirement, consider the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) with [rolling updates as the site update strategy](<../flex_consumption_site_updates/_index.md>).
