---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_custom_container/11_Enable_SSH_connections"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with containers and Azure Functions - Enable SSH connections

[← Enable continuous deployment to Azure](<10_Enable_continuous_deployment_to_Az.md>) · [overview ↑](<_index.md>) · section 11/11 of [Work with containers and Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn how to work with containerized function apps running in Linux containers in an Azure Container Apps environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SSH enables secure communication between a container and a client. With SSH enabled, you can connect to your container using App Service Advanced Tools (Kudu). For easy connection to your container using SSH, Azure Functions provides a base image that has SSH already enabled. You only need to edit your *Dockerfile*, then rebuild, and redeploy the image. You can then connect to the container through the Advanced Tools (Kudu).

1. In your *Dockerfile*, append the string `-appservice` to the base image in your `FROM` instruction, as in the following example:

    ```Dockerfile
    FROM mcr.microsoft.com/azure-functions/node:4-node18-appservice
    ```

    This example uses the SSH-enabled version of the Node.js version 18 base image. Visit the [Azure Functions base image repos](https://mcr.microsoft.com/en-us/catalog?search=functions) to verify that you're using the latest version of the SSH-enabled base image.

1. Rebuild the image by using the `docker build` command, replace the `<DOCKER_ID>` with your Docker Hub account ID, as in the following example.

    ```console
    docker build --tag <DOCKER_ID>/azurefunctionsimage:v1.0.0 .
    ```

1. Push the updated image to Docker Hub, which should take considerably less time than the first push. Only the updated segments of the image need to be uploaded now.

    ```console
    docker push <DOCKER_ID>/azurefunctionsimage:v1.0.0
    ```

1. Azure Functions automatically redeploys the image to your functions app. The process takes place in less than a minute.

1. In the [Azure portal], locate your function app. In the left menu, select **Development Tools** > **SSH**. Select **Go**. Connecting might take a few moments if Azure is still updating the container image.

1. After a connection is established with your container, run the `top` command to view the currently running processes.

    ![Screenshot that shows Linux top command running in an SSH session.](<../../_media/linux_custom_kudu_ssh_top_a04ddc.png>)
*[variant: container-apps]*

## Related content

The following articles provide more information about deploying and managing containers:

- [Azure Container Apps hosting of Azure Functions](<../../06_Hosting_Scale_and_Networking/functions_container_apps_hosting/_index.md>)
- [Azure Functions on Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/functions-overview)
- [Use Azure Functions in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/functions-usage)
- [Azure Functions hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>)
- [Azure Functions on Kubernetes](<../functions_kubernetes_keda.md>)

[Azure portal]: https://portal.azure.com
