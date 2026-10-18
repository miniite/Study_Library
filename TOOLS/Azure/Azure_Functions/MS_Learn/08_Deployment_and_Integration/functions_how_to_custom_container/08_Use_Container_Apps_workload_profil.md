---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_custom_container/08_Use_Container_Apps_workload_profil"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with containers and Azure Functions - Use Container Apps workload profiles

[← Work with images in Azure Functions](<07_Work_with_images_in_Azure_Function.md>) · [Use application settings →](<09_Use_application_settings.md>) · section 8/11 of [Work with containers and Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Learn how to work with containerized function apps running in Linux containers in an Azure Container Apps environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workload profiles are feature of Container Apps that let you better control your deployment resources. Azure Functions on Azure Container Apps also supports workload profiles. For more information, see [Workload profiles in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/workload-profiles-overview).

You can also set the amount of CPU and memory resources allocated to your app.

You can create and manage both workload profiles and resource allocations using the Azure CLI or in the Azure portal.

**Azure CLI**

You enable workload profiles when you create your container app environment. For an example, see [Create a container app in a profile](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/workload-profiles-manage-cli#create-a-container-app-in-a-profile).

You can add, edit, and delete profiles in your environment. For an example, see [Add profiles](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/workload-profiles-manage-cli#add-profiles).  

When you create a containerized function app in an environment that has workload profiles enabled, you should also specify the profile in which to run. Specify the profile by using the `--workload-profile-name` parameter of the [`az functionapp create`](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-create) command, like in this example:

```azurecli
az functionapp create --name <APP_NAME> --storage-account <STORAGE_NAME> --environment MyContainerappEnvironment --resource-group AzureFunctionsContainers-rg --functions-version 4 --runtime <LANGUAGE_STACK> --image <IMAGE_URI> --workload-profile-name <PROFILE_NAME> --cpu <CPU_COUNT> --memory <MEMORY_SIZE> 
```

In the [az functionapp create](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-create) command, the `--environment` parameter specifies the Container Apps environment and the `--image` parameter specifies the image to use for the function app. In this example, replace `<STORAGE_NAME>` with the name you used in the previous section for the storage account. Also, replace `<APP_NAME>` with a name appropriate to you that's unique in the environment.

To set the resources allocated to your app, replace `<CPU_COUNT>` with your desired number of virtual CPUs, with a minimum of 0.5 up to the maximum allowed by the profile. For `<MEMORY_SIZE>`, choose a dedicated memory amount from 1 GB up to the maximum allowed by the profile.

You can use the [az functionapp container set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/container#az-functionapp-config-container-set) command to manage the allocated resources and the workload profile used by your app.

```azurecli
az functionapp container set --name <APP_NAME> --resource-group AzureFunctionsContainers-rg --workload-profile-name  <PROFILE_NAME> --cpu <CPU_COUNT> --memory <MEMORY_SIZE> 
```

**Azure portal**

You enable workload profiles when you create your container app environment. For an example, see [Create a container app in a profile](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/workload-profiles-manage-portal#create-a-container-app-in-a-workload-profile).

You can add, edit, and delete profiles in your environment. For an example, see [Add profiles](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/workload-profiles-manage-portal#add-profiles).

When you create a containerized function app in an environment that has workload profiles enabled, you should also specify the profile in which to run. In the Azure portal, you can choose your profile during the create process.

---
