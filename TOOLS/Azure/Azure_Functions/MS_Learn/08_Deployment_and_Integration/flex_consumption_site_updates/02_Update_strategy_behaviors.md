---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/flex_consumption_site_updates/02_Update_strategy_behaviors"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Site update strategies in Flex Consumption - Update strategy behaviors

[← Strategy comparison](<01_Strategy_comparison.md>) · [Configure your update strategy →](<03_Configure_your_update_strategy.md>) · section 2/5 of [Site update strategies in Flex Consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to configure zero downtime deployments and choose the right site update strategy for your Flex Consumption app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-site-updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This table compares the update process of the two strategies: 

| Recreate strategy | Rolling update strategy |
| --- | --- |
| 1. A site update (code or configuration changes) is applied to your function app.<br>2. The recreate strategy is triggered to update running instances with the new changes.<br>3. The platform forcefully restarts all live and draining instances.<br>4. The scaling system immediately begins provisioning new instances with the updated version (original instances might still be deprovisioning in the background). | 1. A site update (code or configuration changes) is applied to your function app.<br>2. The rolling update strategy is triggered to update running instances with the new changes.<br>3. The platform assigns all live instances to batches.<br>4. At regular intervals, the platform drains one batch of instances. Draining prevents instances from accepting new events while allowing in-progress executions to complete (up to the one hour maximum execution time).<br>5. Simultaneously, the scaling platform provisions new instances running the updated version to replace the draining capacity.<br>6. This process continues until all live instances are running the updated version. |

This table compares the key characteristics of the two strategies: 

| Recreate strategy | Rolling update strategy |
| --- | --- |
| <ul><li>**Brief downtime**: Your app is unavailable while instances restart and scale out.</li><li>**Execution interruption**: In-progress executions are terminated immediately.</li><li>**No completion signal**: Monitor instance logs to track when original instances stop emitting logs.</li></ul> | <ul><li>**Zero downtime**: Deployments are done in batches so that executions complete without forced termination.</li><li>**Asynchronous operations**: Draining and scale-out happen simultaneously without waiting for each other to complete. The scale-out isn't guaranteed to occur before the next drain interval.</li><li>**Overlapping updates**: You can initiate additional rolling updates while one is in progress. All non-latest instances are drained, and only the newest version is scaled out.</li><li>**Dynamic scaling**: The platform adjusts instance count based on current demand during the update.</li><li>**Platform managed capacity**: When demand increases, the platform provisions more instances than it drains. When demand decreases, it creates only the necessary instances to meet current needs. This approach ensures continuous availability while optimizing resource usage.</li></ul> |

 ## Rolling update strategy considerations

Keep these current behaviors and limitations in mind when using the rolling update strategy.

- **Platform-managed parameters**: The platform controls the parameters (such as batch count, instances per batch, number of batches, and drain intervals) that determine rolling update behaviors. These parameters might change to optimize performance and reliability.
- **Changing the strategy is a no-op in GA regions**: In regions where rolling updates are generally available, changing `siteUpdateStrategy.type` doesn't itself trigger a site update. You can safely update the strategy ahead of time and have it apply to your next code or configuration deployment. In regions where rolling updates are still rolling out, changing the strategy is treated like any other configuration change and triggers a site update that uses the *previous* strategy; the new strategy applies starting with the next deployment.
- **No real-time monitoring**: There's currently no visibility into how many instances are draining, how many batches remain, or current progress percentages.
- **No completion signal**: However, you can monitor instance logs to estimate when an update completes.
- **Single-instance scenarios**: Apps running on one instance experience brief downtime similar to recreate, though in-progress executions still complete.
- **Durable Functions**: Because mixing versions during updates can cause unexpected behavior in a Durable orchestration, use an explicit [orchestration version match strategy](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-orchestration-versioning).
- **Infrastructure-as-Code**: Deploying code and configuration changes together triggers multiple rolling updates that might overlap.
- **Backward compatibility**: Make sure that your changes work with the previous version during the rolling update transition period.
