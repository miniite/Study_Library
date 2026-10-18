---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_github_actions/09_Azure_Functions_action"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy to Azure Functions by using GitHub Actions - Azure Functions action

[← Create the workflow configuration file](<08_Create_the_workflow_configuration.md>) · [overview ↑](<_index.md>) · section 9/9 of [Deploy to Azure Functions by using GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Set up continuous deployment for your Azure Functions app by using GitHub Actions with OpenID Connect (OIDC) authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Functions action ([`Azure/functions-action`]) defines how your code is published to an existing function app in Azure, or to a specific slot in your app. 

### Parameters

The following table describes the input parameters supported by [`Azure/functions-action`]:

| Parameter | Description |
| --------- | --------- |
| **app-name** | (Required) The name of your function app in Azure. |
| **package** | (Required) The path to your project to publish. Default: `.` (all files in the repository). |
| **remote-build** | Set to `true` to request a remote build when you deploy to an app in the Flex Consumption plan. The remote build always uses Oryx. Don't also set **scm-do-build-during-deployment** or **enable-oryx-build**. Default: `false`. |
| **scm-do-build-during-deployment** | Allow the Kudu site to perform pre-deployment operations such as [remote builds](<../functions_deployment_technologies/03_Key_concepts.md#remote-build>). Set to `true` to have Kudu build your project during deployment. Default: `false`. For more information, see [`SCM_DO_BUILD_DURING_DEPLOYMENT`](<../../11_Reference/functions_app_settings/_index.md>). |
| **enable-oryx-build** | Allow Kudu to resolve project dependencies by using [Oryx](https://github.com/Microsoft/Oryx). Set both this and **scm-do-build-during-deployment** to `true` to use Oryx instead of the workflow. Default: `false`. Linux only. |
| **slot-name** | The [deployment slot](<../functions_deployment_slots/_index.md>) to deploy to. Default: production slot. |
| **publish-profile** | The name of the GitHub secret that contains your publish profile. Not needed when using the recommended OIDC authentication. |
| **sku** | Set to `flexconsumption` when authenticating with **publish-profile** on a Flex Consumption plan. Not needed with OIDC authentication or other hosting plans. |
| **respect-pom-xml** | (Java only) Set to `true` to derive the deployment artifact from pom.xml. When `true`, set **package** to `.`. Default: `false`. |
| **respect-funcignore** | Set to `true` to honor your .funcignore file and exclude listed paths. Default: `false`. |

The following table shows which parameters are supported for each hosting plan:

| Parameter | Flex Consumption | Elastic Premium | Dedicated | Consumption |
| --------- | :-: | :-: | :-: | :-: |
| **app-name** | Required | Required | Required | Required |
| **package** | Required | Required | Required | Required |
| **remote-build** | Optional | — | — | — |
| **scm-do-build-during-deployment** | — | Optional | Optional | Optional |
| **enable-oryx-build** | — | Optional (Linux) | Optional (Linux) | Optional (Linux) |
| **slot-name** | Not supported | Optional | Optional | Optional |
| **publish-profile** | Not recommended | Not recommended | Not recommended | Not recommended |
| **sku** | publish-profile only | — | — | — |
| **respect-pom-xml** | Optional (Java) | Optional (Java) | Optional (Java) | Optional (Java) |
| **respect-funcignore** | Optional | Optional | Optional | Optional |

### Deployment methods

When you use GitHub Actions, the deployment method depends on your hosting plan:

| Hosting plan | Deployment method |
| ---- | ----- |
| [Flex Consumption](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) | [Package deployment] |
| [Elastic Premium](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) | [ZIP deployment] |
| [Dedicated (App Service)](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) | [ZIP deployment] |
| [Consumption](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>) | Windows: [ZIP deployment]<br/>Linux: [external package URL](<../functions_deployment_technologies/_index.md>)<sup>*</sup> |

\* The ability to run your apps on Linux in a Consumption plan is planned for retirement. For more information, see [Azure Functions Consumption plan hosting](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>).

For more information, see [Deployment technologies in Azure Functions](<../functions_deployment_technologies/_index.md>).

## Next steps

- [Recover from a bad Flex Consumption plan deployment](<../functions_rollback_deployments/_index.md>)
- [Learn more about Azure and GitHub integration](https://learn.microsoft.com/en-us/azure/developer/github/)

[Azure portal]: https://portal.azure.com
[ZIP deployment]: functions-deployment-technologies.md#zip-deployment
[Package deployment]: functions-deployment-technologies.md#flex-consumption-package-deployment
[`Azure/functions-action`]: https://github.com/Azure/functions-action
