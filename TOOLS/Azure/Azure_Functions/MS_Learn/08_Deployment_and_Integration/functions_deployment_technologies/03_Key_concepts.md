---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Key concepts

[← Deployment technology availability](<02_Deployment_technology_availability.md>) · [Deployment behavior by hosting plan - Flex Consumption package deployment →](<04_Deployment_behavior_by_hosting_pla.md>) · section 3/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some key concepts are critical to understanding how deployments work in Azure Functions.

### App content storage by hosting plan

The location of deployed app content depends on the hosting plan and deployment technology:

| Hosting plan | App content storage |
| --- | --- |
| Flex Consumption | A blob deployment container that you configure for the function app. |
| Consumption, Elastic Premium, and Dedicated | The app file system, an Azure Files content share, or an external package URL, depending on the deployment technology. |
| Azure Container Apps | A container image stored in a container registry. |

### Trigger syncing

When a deployment adds, removes, or changes a function or its trigger configuration, the Functions infrastructure must update the trigger metadata for the function app. This synchronization happens automatically for many deployment technologies. However, in some cases, you must manually sync your triggers.

You must always manually sync triggers when using these deployment options:

+ [External package URL](#external-package-url)
+ [Local Git](#local-git)
+ [FTPS](#ftps) 

You can manually sync triggers in one of these ways:

+ Restart your function app in the Azure portal. The Functions host performs a background trigger sync after the application starts. 

+ Use the [`az rest`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-rest) command to send an HTTP POST request that calls the `syncfunctiontriggers` API, as in this example: 

    ```azurecli
    az rest --method post --url https://management.azure.com/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>/providers/Microsoft.Web/sites/<APP_NAME>/syncfunctiontriggers?api-version=2016-08-01
    ```

Keep these considerations in mind for the sync triggers operation: 

+ You must manually restart your function app any time you deploy an updated version of the deployment package by using the same external package URL.
+ For apps running in a Consumption or Elastic Premium plan, you must also [manually sync triggers](#trigger-syncing) in these scenarios:
    + When deployments use an external package URL with a resource manager-based deployment by using ARM templates or Bicep or Terraform files.
    + When you update the deployment package _in-place_ by using the same external package URL.
+ When you add network restrictions to an existing function app, you must guarantee connectivity to the default host storage account set in the `AzureWebJobsStorage` app setting. For more information, see [How to use a secured storage account with Azure Functions](<../../06_Hosting_Scale_and_Networking/configure_networking_how_to/_index.md>).

### Remote build

You can request Azure Functions to perform a remote build of your code project during deployment. In these scenarios, request a remote build instead of building locally:

+ You're deploying an app to a Linux-based function app that you developed on a Windows computer. This situation is commonly the case for Python app development. You can end up with incorrect libraries when you build the deployment package locally on Windows.
+ Your project has dependencies on a [custom package index](<../../04_Languages_and_Development/python_build_options/04_Custom_dependencies.md#remote-build-with-an-extra-index-url>).
+ You want to reduce the size of your deployment package.

How you request a remote build depends on whether your app runs in Azure on Windows or Linux.

**Windows**

All function apps running on Windows have a companion deployment site. This site handles much of the deployment and build logic for Azure Functions.

When you deploy an app to Windows, the deployment process runs language-specific commands, like `dotnet restore` (C#) or `npm install` (JavaScript).

**Linux**

To enable remote build on Linux Consumption, Elastic Premium, and App Service plans, set these application settings:

+ [`ENABLE_ORYX_BUILD=true`](<../../11_Reference/functions_app_settings/_index.md>)
+ [`SCM_DO_BUILD_DURING_DEPLOYMENT=true`](<../../11_Reference/functions_app_settings/_index.md>)

By default, both [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) and the [Azure Functions Extension for Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/10_Compile_the_custom_handler_for_Azu.md#deploy-the-project-to-azure>) perform remote builds when deploying to Linux. Because of this, both tools automatically create these settings for you in Azure.

When you build apps remotely on Linux, they [run from the deployment package](<../deployment_zip_push/07_Run_functions_from_the_deployment.md#run-functions-from-the-deployment-package>).

---

The following considerations apply when using remote builds during deployment:

+ Remote builds are supported for function apps running on Linux in the Consumption plan. However, deployment options are limited for these apps because they don't have a companion deployment site.
+ Function apps running on Linux in an [Elastic Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) or in a [Dedicated (App Service) plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) do have a companion deployment site, but it's limited compared to Windows.
+ Don't set `WEBSITE_RUN_FROM_PACKAGE` when you request a remote build. For Linux Consumption, Elastic Premium, and Dedicated plan apps, instead enable remote build by using the deployment settings described in the **Linux** tab. The deployment process can package the build output and configure the app to run from that package.
+ You might have issues with remote build when your app was created before the feature was made available (August 1, 2019). For older apps, either create a new function app or run `az functionapp update --resource-group <RESOURCE_GROUP_NAME> --name <APP_NAME>` to update your function app. This command might take two tries to succeed.

### Remote build

For Flex Consumption, you request a remote build by passing a remote build parameter when you start deployment. You don't configure remote build by using application settings. For Core Tools and Visual Studio Code, a remote build is always requested when you deploy a Python app. For more information, see [Deployment](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/07_Deployment.md#deployment>).

### App content storage

Flex Consumption stores the current package in the configured deployment storage container. By default, this container is in the same account used by `AzureWebJobsStorage`, but you can [configure a different deployment storage account](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/12_Configure_deployment_settings.md#configure-deployment-settings>).

> **Important**
> The storage account is used to store important app data, sometimes including the application code itself. You should limit access from other apps and users to the storage account.

### App content storage

Depending on the deployment technology, your app content can be stored on the app file system, an Azure Files content share, or at an external package URL. Review **Where app content is stored** for each deployment technology in the next section.

> **Important**
> The storage account is used to store important app data, sometimes including the application code itself. You should limit access from other apps and users to the storage account.

### Secured virtual networks

When your function app has [private endpoints](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>) enabled and public network access is disabled, the deployment endpoint isn't publicly reachable. Push deployment tools, including Core Tools, Visual Studio Code, Azure CLI, GitHub Actions, and Azure Pipelines, send packages to this endpoint. The machine, runner, or agent that performs the deployment must have both network connectivity and DNS resolution for the private deployment endpoint.

You can provide this connectivity in these ways:

+ For Azure Pipelines, use a [self-hosted agent](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/docker) on a connected network or configure a [managed DevOps agent pool with networking](https://learn.microsoft.com/en-us/azure/devops/managed-devops-pools/configure-networking).
+ For GitHub Actions, use a [self-hosted runner](https://docs.github.com/actions/concepts/runners/self-hosted-runners) on a connected network or configure a [GitHub-hosted runner with Azure private networking](https://docs.github.com/organizations/managing-organization-settings/about-azure-private-networking-for-github-hosted-runners-in-your-organization).
+ Connect your development machine by using a [point-to-site VPN](https://learn.microsoft.com/en-us/azure/azure-functions/../vpn-gateway/point-to-site-about), site-to-site VPN, or [ExpressRoute](https://learn.microsoft.com/en-us/azure/azure-functions/../expressroute/expressroute-introduction).

The deployment resource can be in the same virtual network or in a network that has routing and DNS connectivity to the private endpoint, such as a peered virtual network.

Resource Manager-based package deployments don't push the package from the initiating client to the deployment endpoint. Instead, the deployment service retrieves the package from the URL provided in the deployment resource. The package URL and the deployment storage must be accessible to the deployment service. For Flex Consumption, see [Deploy by using Bicep or an Azure Resource Manager template](<../deployment_zip_push/05_Deploy_ZIP_file_with_REST_APIs.md#deploy-by-using-bicep-or-an-azure-resource-manager-template>).

For more information about configuring your function app in a virtual network, see [How to configure Azure Functions with a virtual network](<../../06_Hosting_Scale_and_Networking/configure_networking_how_to/_index.md>).

### App content storage and networking

Azure Functions on Azure Container Apps deploys your app as a container image. The image is stored in a container registry, and networking is managed by the Container Apps environment. For more information, see [Azure Functions on Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview) and [Networking in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking).
