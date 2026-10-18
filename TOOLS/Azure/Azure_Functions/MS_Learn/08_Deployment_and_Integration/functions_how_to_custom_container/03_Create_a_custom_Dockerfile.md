---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_custom_container/03_Create_a_custom_Dockerfile"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with containers and Azure Functions - Create a custom Dockerfile

[← Generate the Dockerfile](<02_Generate_the_Dockerfile.md>) · [Update an image in the registry →](<04_Update_an_image_in_the_registry.md>) · section 3/11 of [Work with containers and Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Learn how to work with containerized function apps running in Linux containers in an Azure Container Apps environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Instead of using a generated Dockerfile, you can manually create one when you need more control over your container image. The [custom-container](https://github.com/Azure/azure-functions-docker/tree/dev/custom-container) folder of the `azure-functions-docker` repository provides these templates to get you started:

| Template | Description |
|----------|-------------|
| [template.Dockerfile](https://github.com/Azure/azure-functions-docker/blob/dev/custom-container/template.Dockerfile) | A commented, step-by-step guide for building a custom container. It includes instructions for multiple language runtimes (Java, .NET isolated, Node.js, PowerShell, Python), optional CA certificate installation, running as a non-root user, and enabling SSH for Kudu debugging. |
| [sample.Dockerfile](https://github.com/Azure/azure-functions-docker/blob/dev/custom-container/sample.Dockerfile) | A ready-to-use example built from the template that creates a Java-based Azure Functions container with SSH enabled for Kudu debugging. |

## Create your function app in a container

With a Functions-generated Dockerfile in your code project, you can use Docker to create the containerized function app on your local computer. The following `docker build` command creates an image of your containerized functions from the project in the local directory:

```console
docker build --tag <DOCKER_ID>/<IMAGE_NAME>:v1.0.0 .
```

For an example of how to create the container, see [Build the container image and verify locally](<../functions_create_container_registry/03_Build_the_container_image_and_veri.md#build-the-container-image-and-verify-locally>).
