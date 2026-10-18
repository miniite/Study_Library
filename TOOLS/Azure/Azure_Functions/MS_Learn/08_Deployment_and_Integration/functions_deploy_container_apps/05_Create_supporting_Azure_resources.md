---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deploy_container_apps/05_Create_supporting_Azure_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first containerized functions on Azure Container Apps - Create supporting Azure resources for your function

[← Publish the container image to a registry](<04_Publish_the_container_image_to_a_r.md>) · [Create and configure a function app on Azure with the image →](<06_Create_and_configure_a_function_ap.md>) · section 5/8 of [Create your first containerized functions on Azure Container Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Get started with Azure Functions on Azure Container Apps by deploying your first function app from a Linux image in a container registry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can deploy your container to Azure, you need to create three resources:

* A [resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/overview), which is a logical container for related resources.
* A [Storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-account-create), which is used to maintain state and other information about your functions.
* An Azure Container Apps environment with a Log Analytics workspace.
* A user-assigned managed identity, which enables your function app to securely connect to Azure resources without using shared secrets. Connections to both the Azure Storage account and to the Azure Container Registry instance are instead made using Microsoft Entra authentication with the identity, which is recommended for this scenario.

>**Note**
>Docker Hub doesn't support managed identities. 

Use these commands to create your required Azure resources: 

1. If necessary, sign in to Azure:

    The [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command signs you into your Azure account. Use `az account set` when you have more than one subscription associated with your account.

1. Run the following command to update the Azure CLI to the latest version:
     
    ```azurecli
    az upgrade
    ```
   
    If your version of Azure CLI isn't the latest version, an installation begins. The manner of upgrade depends on your operating system. You can proceed after the upgrade is complete.

1. Run the following commands that upgrade the Azure Container Apps extension and register namespaces required by Container Apps:

    ```azurecli
    az extension add --name containerapp --upgrade -y
    az provider register --namespace Microsoft.Web 
    az provider register --namespace Microsoft.App 
    az provider register --namespace Microsoft.OperationalInsights 
    ```

1. Create a resource group named `AzureFunctionsContainers-rg`.

    
    ```azurecli
    az group create --name AzureFunctionsContainers-rg --location eastus
    ```
 
    This [`az group create`](https://learn.microsoft.com/en-us/cli/azure/group#az-group-create) command creates a resource group in the East US region. If you instead want to use a region near you, using an available region code returned from the [az account list-locations](https://learn.microsoft.com/en-us/cli/azure/account#az-account-list-locations) command. You must modify subsequent commands to use your custom region instead of `eastus`.

1. Create Azure Container App environment with workload profiles enabled.

    ```azurecli
    az containerapp env create --name MyContainerappEnvironment --enable-workload-profiles --resource-group AzureFunctionsContainers-rg --location eastus
    ```
    This command can take a few minutes to complete.

1. Create a general-purpose storage account in your resource group and region, without shared key access.

    ```azurecli
    az storage account create --name <STORAGE_NAME> --location eastus --resource-group AzureFunctionsContainers-rg --sku Standard_LRS --allow-blob-public-access false --allow-shared-key-access false
    ```

    The [`az storage account create`](https://learn.microsoft.com/en-us/cli/azure/storage/account#az-storage-account-create) command creates the storage account that can only be accessed by using Microsoft Entra-authenticated identities that have been granted permissions to specific resources. 

    In the previous example, replace `<STORAGE_NAME>` with a name that is appropriate to you and unique in Azure Storage. Storage names must contain 3 to 24 characters numbers and lowercase letters only. `Standard_LRS` specifies a general-purpose account [supported by Functions](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>).

1. Create a managed identity and use the returned `principalId` to grant it both access to your storage account and pull permissions in your registry instance. 

    ```azurecli
    principalId=$(az identity create --name <USER_IDENTITY_NAME> --resource-group AzureFunctionsContainers-rg --location eastus --query principalId -o tsv) 
    acrId=$(az acr show --name <REGISTRY_NAME> --query id --output tsv)
    az role assignment create --assignee-object-id $principalId --assignee-principal-type ServicePrincipal --role acrpull --scope $acrId
    storageId=$(az storage account show --resource-group AzureFunctionsContainers-rg --name <STORAGE_NAME> --query 'id' -o tsv)
    az role assignment create --assignee-object-id $principalId --assignee-principal-type ServicePrincipal --role "Storage Blob Data Owner" --scope $storageId
    ```

    The [`az identity create`](https://learn.microsoft.com/en-us/cli/azure/identity#az-identity-create) command creates a user-assigned managed identity and the [`az role assignment create`](https://learn.microsoft.com/en-us/cli/azure/role/assignment#az-role-assignment-create) commands adds your identity to the required roles. Replace `<REGISTRY_NAME>`, `<USER_IDENTITY_NAME>`, and `<STORAGE_NAME>` with the name your existing container registry, the name for your managed identity, and the storage account name, respectively. The managed identity can now be used by an app to access both the storage account and Azure Container Registry without using shared secrets.
