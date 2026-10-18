---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/flex_consumption_site_updates"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Site update strategies in Flex Consumption

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure zero downtime deployments and choose the right site update strategy for your Flex Consumption app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you host your app with Azure Functions in the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>), you can control how updates are deployed to running instances. A site update occurs whenever you deploy code, modify application settings, or change other configuration properties. The Flex Consumption plan provides a configuration setting (`SiteUpdateStrategy`) that you can use to control whether your function app experiences downtime during these updates and how in-progress executions are handled.

The Flex Consumption plan currently supports these update strategies:

- **Recreate**: Restarts all running instances after updating your app with the latest changes. This approach might cause brief downtime while instances are recycled and preserves the default behavior from other Azure Functions hosting plans.
- **Rolling update**: Provides zero-downtime deployments by draining and replacing instances in batches. In-progress executions complete naturally without forced termination.

## Sections (read in order)

1. [Strategy comparison](<01_Strategy_comparison.md>)
2. [Update strategy behaviors](<02_Update_strategy_behaviors.md>)
3. [Configure your update strategy](<03_Configure_your_update_strategy.md>)
4. [Monitoring site updates](<04_Monitoring_site_updates.md>)
5. [FAQ](<05_FAQ.md>)
