---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/container_concepts/02_Feature_support_comparison"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Linux container support in Azure Functions - Feature support comparison

[← Container hosting options](<01_Container_hosting_options.md>) · [Maintaining custom containers →](<03_Maintaining_custom_containers.md>) · section 2/3 of [Linux container support in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Describes the options for and benefits of running your function code in Linux containers in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The degree to which various features and behaviors of Azure Functions are supported when running your function app in a container depends on the container hosting option you choose.

| Feature/behavior | [Container Apps (recommended)][Azure Container Apps v2] | [Container Apps (legacy)](<../functions_container_apps_hosting/_index.md>)<sup>1</sup> | [Premium plan](<../functions_premium_plan/_index.md>) | [Dedicated plan](<../dedicated_plan.md>) | [Kubernetes] |
| ------ | ------ | ------ | ------ | ------ | ------|
| Product support | Yes | Yes | Yes | Yes | No |
| Functions portal integration | Yes | No | Yes | Yes | No |
| [Event-driven scaling](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>) | Yes ([scale rules](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/scale-app#scale-rules)) | Yes<sup>5</sup> | Yes | No | No |
| Maximum scale (instances) | 1000<sup>2</sup> | 1000<sup>2</sup> | 100<sup>3</sup> | 10-30<sup>4</sup> | Varies by cluster |
| [Scale-to-zero instances](<../../05_Triggers_and_Bindings/event_driven_scaling/05_Scale_in_behaviors.md#scale-in-behaviors>) | Yes | Yes | No | No | KEDA |
| Execution time limit | Unbounded<sup>6</sup> | Unbounded<sup>6</sup> | Unbounded<sup>7</sup> | Unbounded<sup>8</sup> | None |
| [Core Tools deployment](<../../04_Languages_and_Development/functions_run_local/09_Deploy_containers.md#deploy-containers>) | No | No | No | No | [`func kubernetes`](<../../11_Reference/functions_core_tools_reference/21_func_kubernetes_deploy.md#func-kubernetes-deploy>) |
| [Revisions](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/revisions) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/revisions) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/revisions) | No | No | No |
| [Deployment slots](<../../08_Deployment_and_Integration/functions_deployment_slots/_index.md>) | No | No | Yes | Yes | No |
| [Streaming logs](<../../07_Security_Monitoring_and_Troubleshooting/streaming_logs.md>) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/log-streaming) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/log-streaming) | Yes | Yes | No |
| [Console access](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/container-console) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/container-console) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/container-console) | Yes (using [Kudu](<../../08_Deployment_and_Integration/functions_how_to_custom_container/11_Enable_SSH_connections.md#enable-ssh-connections>)) | Yes (using [Kudu](<../../08_Deployment_and_Integration/functions_how_to_custom_container/11_Enable_SSH_connections.md#enable-ssh-connections>)) | Yes (in pods [using `kubectl`](https://kubernetes.io/docs/reference/kubectl/)) |
| Cold start mitigation | [Scale rules](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/scale-app#scale-rules) | Minimum replicas | [Always-ready/pre-warmed instances](<../functions_premium_plan/02_Eliminate_cold_starts.md#eliminate-cold-starts>) | n/a | n/a |
| [App Service authentication](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-authentication-authorization) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/authentication) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/authentication) | Yes | Yes | No |
| [Custom domain names](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-web-tutorial-custom-domain) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/custom-domains-certificates) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/custom-domains-certificates) | Yes | Yes | No |
| [Private key certificates](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-tls) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/custom-domains-certificates) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/custom-domains-certificates) | Yes | Yes | No |
| Virtual networks | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking) | Yes | Yes | Yes |
| Availability zones | [Yes](https://learn.microsoft.com/en-us/azure/reliability/reliability-azure-container-apps) | [Yes](https://learn.microsoft.com/en-us/azure/reliability/reliability-azure-container-apps) | Yes | Yes | Yes |
| Diagnostics | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/troubleshooting#use-the-diagnose-and-solve-problems-tool) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/troubleshooting#use-the-diagnose-and-solve-problems-tool) | [Yes](<../../07_Security_Monitoring_and_Troubleshooting/functions_diagnostics.md>) | [Yes](<../../07_Security_Monitoring_and_Troubleshooting/functions_diagnostics.md>) | No |
| Dedicated hardware | Yes ([workload profiles](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/workload-profiles-overview)) | Yes ([workload profiles](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/workload-profiles-overview)) | No | Yes | Yes |
| Dedicated GPUs | Yes ([workload profiles](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/workload-profiles-overview)) | Yes ([workload profiles](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/workload-profiles-overview)) | No | No | Yes |
| [Configurable memory/CPU count](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/workload-profiles-overview) | Yes | Yes | No | No | Yes |
| "Free grant" option | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/billing#consumption-plan) | [Yes](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/billing#consumption-plan) | No | No | No |
| Pricing details | [Container Apps billing](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/billing) | [Container Apps billing](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/billing) | [Premium plan billing](<../functions_premium_plan/01_Billing.md#billing>) | [Dedicated plan billing](<../dedicated_plan.md#billing>) | [AKS pricing](https://learn.microsoft.com/en-us/azure/aks/free-standard-pricing-tiers) |
| Service name requirements | 2-32 characters: limited to lowercase letters, numbers, and hyphens. Must start with a letter and end with an alphanumeric character. | 2-32 characters: limited to lowercase letters, numbers, and hyphens. Must start with a letter and end with an alphanumeric character. | Fewer than 64 characters: limited to alphanumeric characters and hyphens. Can't start with or end in a hyphen. | Fewer than 64 characters: limited to alphanumeric characters and hyphens. Can't start with or end in a hyphen. | Fewer than 253 characters: limited to alphanumeric characters and hyphens. Must start and end with an alphanumeric character. |

1. Planned for future deprecation. Instead, use native Container Apps hosting.
2. On Container Apps, the default is 10 instances, but you can set the [maximum number of replicas](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/scale-app#scale-definition), which has an overall maximum of 1000. This setting is honored as long as there's enough cores quota available. When you create your function app from the Azure portal, you're limited to 300 instances.
3. In some regions, Linux apps on a Premium plan can scale to 100 instances. For more information, see the [Premium plan article](<../functions_premium_plan/05_Region_max_scale_out.md#region-max-scale-out>). <br/>
4. For specific limits for the various App Service plan options, see the [App Service plan limits](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/azure-subscription-service-limits#azure-app-service-limits).
5. Requires [KEDA](<../../08_Deployment_and_Integration/functions_kubernetes_keda.md>); supported by most triggers. To learn which triggers support event-driven scaling, see [Considerations for Container Apps hosting](<../functions_container_apps_hosting/07_Considerations_for_Container_Apps.md#considerations-for-container-apps-hosting>).  
6. When the [minimum number of replicas](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/scale-app#scale-definition) is set to zero, the default timeout depends on the specific triggers used in the app.
7. There's no maximum execution timeout duration enforced. However, the grace period given to a function execution is 60 minutes [during scale in](<../../05_Triggers_and_Bindings/event_driven_scaling/05_Scale_in_behaviors.md#scale-in-behaviors>), and a grace period of 10 minutes is given during platform updates.
8. Requires the App Service plan be set to [Always On](<../dedicated_plan.md#always-on>). A grace period of 10 minutes is given during platform updates.
