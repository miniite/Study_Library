---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_deploy_container/05_Create_supporting_Azure_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first containerized Azure Functions - Create supporting Azure resources for your function

[← Publish the container image to a registry](<04_Publish_the_container_image_to_a_r.md>) · [Create and configure a function app on Azure with the image →](<06_Create_and_configure_a_function_ap.md>) · section 5/7 of [Create your first containerized Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Get started by deploying your first function app from a Linux image in a container registry to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can deploy your container to Azure, you need to create three resources:

* A [resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/overview), which is a logical container for related resources.
* A [Storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-account-create), which is used to maintain state and other information about your functions.
* A function app, which provides the environment for executing your function code. A function app maps to your local function project and lets you group functions as a logical unit for easier management, deployment, and sharing of resources. 

>**Important**
>This article currently shows how to connect to both the Azure Storage account and your container registry by using connection strings and other shared secret credentials. For the best security, use only a managed identity-based connection to both your storage account and to Azure Container Registry using Microsoft Entra authentication. For more information, see the [Functions developer guide](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/_index.md>).

Use the following commands to create these items. Both Azure CLI and PowerShell are supported. To create your Azure resources by using Azure PowerShell, you also need the [Az PowerShell module](https://learn.microsoft.com/en-us/powershell/azure/install-az-ps), version 5.9.0 or later.

1. If you didn't already, sign in to Azure.

    # [Azure CLI](#tab/azure-cli)
    ```azurecli
    az login
    ```

    The [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command signs you into your Azure account.

    # [Azure PowerShell](#tab/azure-powershell) 
    ```azurepowershell
    Connect-AzAccount
    ```

    The [Connect-AzAccount](https://learn.microsoft.com/en-us/powershell/module/az.accounts/connect-azaccount) cmdlet signs you into your Azure account.

    ---

1. Create a resource group named `AzureFunctionsContainers-rg` in your chosen region.

    # [Azure CLI](#tab/azure-cli)
    
    ```azurecli
    az group create --name AzureFunctionsContainers-rg --location <REGION>
    ```
 
    The [`az group create`](https://learn.microsoft.com/en-us/cli/azure/group#az-group-create) command creates a resource group. In the preceding command, replace `<REGION>` with a region near you, using an available region code returned from the [az account list-locations](https://learn.microsoft.com/en-us/cli/azure/account#az-account-list-locations) command.

    # [Azure PowerShell](#tab/azure-powershell)

    ```azurepowershell
    New-AzResourceGroup -Name AzureFunctionsContainers-rg -Location <REGION>
    ```

    The [`New-AzResourceGroup`](https://learn.microsoft.com/en-us/powershell/module/az.resources/new-azresourcegroup) command creates a resource group. You generally create your resource group and resources in a region near you, using an available region returned from the [`Get-AzLocation`](https://learn.microsoft.com/en-us/powershell/module/az.resources/get-azlocation) cmdlet.

    ---

1. Create a general-purpose storage account in your resource group and region.

    # [Azure CLI](#tab/azure-cli)

    ```azurecli
    az storage account create --name <STORAGE_NAME> --location <REGION> --resource-group AzureFunctionsContainers-rg --sku Standard_LRS
    ```

    The [`az storage account create`](https://learn.microsoft.com/en-us/cli/azure/storage/account#az-storage-account-create) command creates the storage account. 

    # [Azure PowerShell](#tab/azure-powershell)

    ```azurepowershell
    New-AzStorageAccount -ResourceGroupName AzureFunctionsContainers-rg -Name <STORAGE_NAME> -SkuName Standard_LRS -Location <REGION>
    ```

    The [`New-AzStorageAccount`](https://learn.microsoft.com/en-us/powershell/module/az.storage/new-azstorageaccount) cmdlet creates the storage account.

    ---

    In the previous example, replace `<STORAGE_NAME>` with a name that you choose and that's unique in Azure Storage. Storage names can contain 3 to 24 characters, numbers, and lowercase letters only. `Standard_LRS` specifies a general-purpose account [supported by Functions](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>).
    
1. Use the command to create a Premium plan for Azure Functions named `myPremiumPlan` in the **Elastic Premium 1** pricing tier (`--sku EP1`), in your `<REGION>`, and in a Linux container (`--is-linux`).

    # [Azure CLI](#tab/azure-cli)
    ```azurecli
    az functionapp plan create --resource-group AzureFunctionsContainers-rg --name myPremiumPlan --location <REGION> --number-of-workers 1 --sku EP1 --is-linux
    ```
    # [Azure PowerShell](#tab/azure-powershell)
    ```powershell
    New-AzFunctionAppPlan -ResourceGroupName AzureFunctionsContainers-rg -Name MyPremiumPlan -Location <REGION> -Sku EP1 -WorkerType Linux
    ```
    ---
    We use the Premium plan here, which can scale as needed. For more information about hosting, see [Azure Functions hosting plans comparison](<../../01_Overview_and_Resources/functions_scale/_index.md>). For more information on how to calculate costs, see the [Functions pricing page](https://azure.microsoft.com/pricing/details/functions/).

    The command also creates an associated Azure Application Insights instance in the same resource group, with which you can monitor your function app and view logs. For more information, see [Monitor Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/_index.md>). The instance incurs no costs until you activate it.
