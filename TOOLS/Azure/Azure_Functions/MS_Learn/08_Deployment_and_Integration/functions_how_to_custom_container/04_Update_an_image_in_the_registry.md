---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_custom_container/04_Update_an_image_in_the_registry"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with containers and Azure Functions - Update an image in the registry

[← Create a custom Dockerfile](<03_Create_a_custom_Dockerfile.md>) · [Create a containerized function app using the Azure portal →](<05_Create_a_containerized_function_ap.md>) · section 4/11 of [Work with containers and Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn how to work with containerized function apps running in Linux containers in an Azure Container Apps environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you make changes to your functions code project or need to update to the latest base image, rebuild the container locally. Republish the updated image to your chosen container registry. The following command rebuilds the image from the root folder with an updated version number and pushes it to your registry:

**Azure Container Registry**

```azurecli
az acr build --registry <REGISTRY_NAME> --image <LOGIN_SERVER>/azurefunctionsimage:v1.0.1 .
```

Replace `<REGISTRY_NAME>` with your Container Registry instance and `<LOGIN_SERVER>` with the sign-in server name.

**Docker Hub**

```console
docker build --tag <DOCKER_ID> azurefunctionsimage:v1.0.1 .
docker push <DOCKER_ID> azurefunctionsimage:v1.0.1
```

Replace `<DOCKER_ID>` with your Docker Hub account ID.

---

Update an existing deployment to use the new image. You can update the function app to use the new image either by using the Azure CLI or in the [Azure portal]: 

**Azure CLI**

```azurecli
az functionapp config container set --image <IMAGE_NAME> --registry-password <SECURE_PASSWORD>--registry-username <USER_NAME> --name <APP_NAME> --resource-group <RESOURCE_GROUP>
```

In this example, `<IMAGE_NAME>` is the full name of the new image with version. Private registries require you to supply a username and password. Store these credentials securely.

**Azure portal**

*[variant: container-apps]*

1. In the [Azure portal], locate your function app. In the left menu, select **Settings** > **Configuration**.

1. Under **Image settings**, update the **Image tag** value to the update version in the registry, and then select **Save**.

The specified image version is deployed to your app.
*[variant: azure-functions]*

1. In the [Azure portal], locate your function app. In the left menu, select **Deployment** > **Deployment Center**.

1. Under **Settings**, for **Source**, select **Container registry**, update the **Full Image Name and Tag** value to the update version in the registry, and then select **Save**.

The specified image version is deployed to your app.

---

*[variant: azure-functions]*
You should also consider [enabling continuous deployment](#enable-continuous-deployment-to-azure).
*[variant: azure-functions]*

<a name="azure-portal-create-using-containers"></a>
