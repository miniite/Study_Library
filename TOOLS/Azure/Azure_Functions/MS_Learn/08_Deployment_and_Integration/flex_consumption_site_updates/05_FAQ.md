---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/flex_consumption_site_updates/05_FAQ"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Site update strategies in Flex Consumption - FAQ

[← Monitoring site updates](<04_Monitoring_site_updates.md>) · [overview ↑](<_index.md>) · section 5/5 of [Site update strategies in Flex Consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to configure zero downtime deployments and choose the right site update strategy for your Flex Consumption app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here are some common questions about site update strategies.

### How do rolling updates differ from deployment slots?

Unlike deployment slots, rolling updates don't require extra infrastructure. Set `siteUpdateStrategy.type` to `"RollingUpdate"` for zero-downtime deployments.

Rolling updates preserve in-progress executions, while deployment slots terminate them during swaps. [Certain site properties](<../functions_deployment_slots/04_Manage_settings.md#manage-settings>) and sticky settings can't be swapped and require modifying the production slot directly.

Unlike deployment slots, rolling updates don't provide a separate environment for you to canary test changes or route a percentage of live traffic to. If you need these features, use a plan that supports deployment slots, like Elastic Premium, or manage separate Flex Consumption apps behind a traffic manager.

### How do I roll back a site update?

There's currently no feature to roll back a site update. If a rollback is necessary, initiate another site update with the previous state of code or configuration. For a complete guide, see [Recover from a bad Flex Consumption plan deployment](<../functions_rollback_deployments/_index.md>).

### How are timer triggers handled?

Timer triggers maintain their singleton nature. Once a timer-triggered function app is marked for drain, new timer functions run on the latest version.

### I'm seeing runtime errors during the rolling update

If new instances fail to start or encounter runtime errors, the problem is likely in the application code, dependencies, configuration settings, or environment variables that you modified.

To resolve the problem, redeploy your last known healthy version to restore the runtime. Then test your proposed changes in a development or staging environment before reattempting. Review error logs to identify what specific change caused the problem.

## Next steps

- [Learn more about the Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>)
- [Learn more about how deployments differ in Flex Consumption](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/07_Deployment.md#deployment>)
- [Learn how to write infrastructure-as-code templates](<../../04_Languages_and_Development/functions_infrastructure_as_code/_index.md>)
