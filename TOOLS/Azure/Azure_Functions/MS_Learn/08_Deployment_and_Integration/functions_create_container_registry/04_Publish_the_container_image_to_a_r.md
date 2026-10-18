---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_create_container_registry/04_Publish_the_container_image_to_a_r"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-container-registry"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a function app in a local Linux container - Publish the container image to a registry

[← Build the container image and verify locally](<03_Build_the_container_image_and_veri.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create a function app in a local Linux container](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Get started with Azure Functions by creating a containerized function app on your local computer and publishing the image to a container registry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-container-registry](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-container-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To make your container image available for deployment to a hosting environment, you must push it to a container registry. As a security best practice, you should use an Azure Container Registry instance and enforce managed identity-based connections. Docker Hub requires you to authenticate using shared secrets, which make your deployments more vulnerable.   

**Azure Container Registry**

Azure Container Registry is a private registry service for building, storing, and managing container images and related artifacts. You should use a private registry service for publishing your containers to Azure services.

1. Use this command to sign in to your registry instance using your current Azure credentials. Replace `<REGISTRY-NAME>` with the name of your Container Registry instance.

    ```azurecli
    az acr login --name <REGISTRY-NAME>
    ```

1. Use this command to tag your image with the fully qualified name of your registry login server. Replace `<LOGIN-SERVER>` with the fully qualified name of your registry login server and `<DOCKER-ID>` with your Docker ID.

    ```docker
    docker tag <DOCKER-ID>/azurefunctionsimage:v1.0.0 <LOGIN-SERVER>/azurefunctionsimage:v1.0.0 
    ```

1.  Use this command to push the container to your registry instance:
 
    ```docker
    docker push <LOGIN-SERVER>/azurefunctionsimage:v1.0.0
    ```
 
**Docker Hub**

Docker Hub is a container registry that hosts images and provides image and container services. 

1. If you haven't already signed in to Docker, do so with the [`docker login`](https://docs.docker.com/reference/cli/docker/login/) command. This command prompts you for your username and password. A "sign in succeeded" message confirms that you're signed in.

    ```console
    docker login
    ```

1. After you've signed in, push the image to Docker Hub by using the [`docker push`](https://docs.docker.com/reference/cli/docker/image/push/) command, again replace the `<DOCKER-ID>` with your Docker Hub account ID.

    ```console
    docker image push <DOCKER-ID>/azurefunctionsimage:v1.0.0
    ```

    Depending on your network speed, pushing the image for the first time might take a few minutes. Subsequent changes are pushed faster. 

---

[authorization keys]: ../articles/azure-functions/functions-bindings-http-webhook-trigger.md#authorization-keys

## Next steps

> [!div class="nextstepaction"]  
> [Working with containers and Azure Functions](<../functions_how_to_custom_container/_index.md>)
