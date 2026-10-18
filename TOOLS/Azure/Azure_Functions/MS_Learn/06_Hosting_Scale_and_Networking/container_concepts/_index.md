---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/container_concepts"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Linux container support in Azure Functions

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Describes the options for and benefits of running your function code in Linux containers in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/container-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you plan and develop your individual functions to run in Azure Functions, focus on the code itself. Azure Functions makes it easy to deploy just your code project to a function app in Azure. When you deploy your project to a Linux function app, your code runs in a container that Azure Functions creates for you automatically. This container seamlessly integrates with Functions management tools. 

Functions also supports containerized function app deployments. In a containerized deployment, you create your own function app instance in a local Docker container from a supported base image. You can then deploy this _containerized_ function app to a hosting environment in Azure. Creating your own function app container lets you customize or otherwise control the immediate runtime environment of your function code. 

> **Important**
> When you create your own containers, you're required to keep the base image of your container updated to the latest supported base image. Supported base images for Azure Functions are language-specific. See the [Azure Functions base image repos](https://mcr.microsoft.com/catalog?search=functions). 
>
> The Functions team is committed to publishing monthly updates for these base images. Regular updates include the latest minor version updates and security fixes for both the Functions runtime and languages. You should regularly update your container from the latest base image and redeploy the updated version of your container. For more information, see [Maintaining custom containers](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/container-concepts#maintaining-custom-containers).

## Sections (read in order)

1. [Container hosting options](<01_Container_hosting_options.md>)
2. [Feature support comparison](<02_Feature_support_comparison.md>)
3. [Maintaining custom containers](<03_Maintaining_custom_containers.md>)
