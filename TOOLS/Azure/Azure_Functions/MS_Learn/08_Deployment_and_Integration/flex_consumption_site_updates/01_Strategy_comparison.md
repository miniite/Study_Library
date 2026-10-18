---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/flex_consumption_site_updates/01_Strategy_comparison"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Site update strategies in Flex Consumption - Strategy comparison

[← overview](<_index.md>) · [Update strategy behaviors →](<02_Update_strategy_behaviors.md>) · section 1/5 of [Site update strategies in Flex Consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to configure zero downtime deployments and choose the right site update strategy for your Flex Consumption app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This table compares the two site update strategies:

| Consideration | Recreate | Rolling update |
| --- | --- | --- |
| Downtime | Brief downtime as your app scales out from zero after the restart | No period of downtime |
| In-progress executions | Forcefully terminated | Allowed to complete within the [60-minute scale-in grace period](<../../01_Overview_and_Resources/functions_scale/_index.md>) (HTTP functions limited to 230-second timeout) |
| Deployment time | Faster - instances are restarted immediately | Slower - instances are updated in batches at regular intervals |
| Backward compatibility | Not necessary as one version runs at a time | Changes must be backward compatible, especially with stateful workloads or breaking changes |
| How to set | Default behavior, consistent with other hosting plans | Opt-in configuration |
| Use when... | ✔ You need fast deployments.<br>✔ Brief downtime is acceptable.<br>✔ You're deploying breaking changes and need a clean restart.<br>✔ Your functions are stateless and can handle interruptions. | ✔ You require zero-downtime deployments.<br>✔ You have long-running or critical functions that can't be interrupted.<br>✔ Your changes are backward-compatible.<br>✔ You must preserve in-progress executions. |
