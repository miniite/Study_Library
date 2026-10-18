---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/container_concepts/03_Maintaining_custom_containers"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Linux container support in Azure Functions - Maintaining custom containers

[← Feature support comparison](<02_Feature_support_comparison.md>) · [overview ↑](<_index.md>) · section 3/3 of [Linux container support in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Describes the options for and benefits of running your function code in Linux containers in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create your own containers, keep the base image of your container updated to the latest supported base image. Supported base images for Azure Functions are language-specific and are found in the [Azure Functions base image repos](https://mcr.microsoft.com/catalog?search=functions). 

The Functions team is committed to publishing monthly updates for these base images. Regular updates include the latest minor version updates and security fixes for both the Functions runtime and languages. Regularly update your container from the latest base image and redeploy the updated version of your container. 

Choose your base image based on the language stack you're using in your function app. The following table provides examples for each stack. In general, the tag starts with `4-` to indicate the V4 Functions runtime. When new minor versions are released, this tag is updated to point to the new version. As you periodically rebuild your custom image, you pull the new versions through that same tag, so your app has the same updates. Don't use tags that specify minor runtime versions, as these tags don't receive updates. Your app potentially remains on an unpatched version, no matter how often you rebuild your custom image.

| Language Stack | Example recommended base image tags |
|----------------|----------------|
| .NET (isolated worker model) | `mcr.microsoft.com/azure-functions/dotnet-isolated:4-dotnet-isolated8.0` or<br/>`mcr.microsoft.com/azure-functions/dotnet-isolated:4-dotnet-isolated8.0-appservice`<br/><br/>(These examples target .NET 8. Select the appropriate image for the .NET version you need.) |
| .NET (legacy in-process model) | `mcr.microsoft.com/azure-functions/dotnet:4-dotnet8.0` or<br/>`mcr.microsoft.com/azure-functions/dotnet:4-dotnet8.0-appservice`<br/><br/>(Support ends for the in-process model on November 10, 2026. [Migrate to the isolated worker model](https://aka.ms/af-dotnet-isolated-migration) as soon as possible.) |
| Java | `mcr.microsoft.com/azure-functions/java:4-java21` or<br/>`mcr.microsoft.com/azure-functions/java:4-java21-appservice`<br/><br/>(These examples target Java 21. Select the appropriate image for the Java version you need.) |
| Node.js (JavaScript or TypeScript) | `mcr.microsoft.com/azure-functions/node:4-node22` or<br/>`mcr.microsoft.com/azure-functions/node:4-node22-appservice`<br/><br/>(These examples target Node.js 22. Select the appropriate image for the Node.js version you need.) |
| PowerShell | `mcr.microsoft.com/azure-functions/powershell:4-powershell7.6` or<br/>`mcr.microsoft.com/azure-functions/powershell:4-powershell7.6-appservice`<br/><br/>(These examples target PowerShell 7.6. Select the appropriate image for the PowerShell version you need.) |
| Python | `mcr.microsoft.com/azure-functions/python:4-python3.12` or<br/>`mcr.microsoft.com/azure-functions/python:4-python3.12-appservice`<br/><br/>(These examples target Python 3.12. Select the appropriate image for the Python version you need.) |
| Custom handlers / other | `mcr.microsoft.com/azure-functions/base:4` or<br/>`mcr.microsoft.com/azure-functions/base:4-appservice` |

Base images ending in `-appservice` enable SSH and remote debugging from the platform. Unless you need these capabilities, use the base images without the `-appservice` suffix.

> **Important**
> It isn't sufficient to just have one of the preceding tags in your Dockerfile. You need to regularly pull the latest image from that tag so that your custom image can be rebuilt to include the latest updates. If you don't pull the latest image and rebuild, your app continues to run on the old base image.

When you create or deploy your own containerized app by using a custom image, you're responsible for making sure that your custom image stays up-to-date with the released base images. In addition to new features and improvements, these base image updates can also include security updates that are critical for your app. To ensure your app is protected, make sure you're staying up to date. Regularly pull the latest version of the base image, rebuild your custom container image, and redeploy your app to use it.

In some cases, Microsoft is required to make platform-level changes that could mean that an app in a custom container using an old base image might stop working properly. For such major changes, Microsoft rolls out updated images well in advance so that apps that take regular updates aren't negatively impacted. To avoid potential problems with your apps running in custom containers, make sure you don't fall too far behind the latest minor version released. During a support case, if Microsoft determines that your app is experiencing problems because it's on an older or unsupported version, Microsoft requests that you update your container to the latest base image version before continuing with support.

## Getting started

Use these links to get started working with Azure Functions in Linux containers:

| I want to... | See article: |
| --- | --- |
| Deploy functions to Azure Container Apps (recommended) | [Create your first containerized functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-usage) |
| Create my first containerized functions locally | [Create a function app in a local Linux container](<../../08_Deployment_and_Integration/functions_create_container_registry/_index.md>) |
| Deploy containerized functions to a Premium or Dedicated plan | [Create your first containerized Azure Functions](<../../04_Languages_and_Development/functions_deploy_container/_index.md>) |

## Related articles

+ [Working with containers and Azure Functions](<../../08_Deployment_and_Integration/functions_how_to_custom_container/_index.md>)

[Azure Container Apps v2]: ../container-apps/functions-overview.md
[Azure Container Apps]: functions-container-apps-hosting.md
[Kubernetes]: functions-kubernetes-keda.md
[Azure Functions]: functions-how-to-custom-container.md?pivots=azure-functions#azure-portal-create-using-containers
