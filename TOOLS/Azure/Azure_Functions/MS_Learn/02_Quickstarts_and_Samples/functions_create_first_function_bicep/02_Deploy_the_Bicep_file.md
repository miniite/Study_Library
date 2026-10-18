---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_first_function_bicep/02_Deploy_the_Bicep_file"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-bicep"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create and deploy Azure Functions resources using Bicep - Deploy the Bicep file

[← Prerequisites + Review the Bicep file](<01_Prerequisites_Review_the_Bicep_fil.md>) · [Next steps →](<03_Next_steps.md>) · section 2/3 of [Quickstart: Create and deploy Azure Functions resources using Bicep](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Create and deploy to Azure a simple HTTP triggered serverless function using Bicep.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-bicep](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-bicep); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Save the Bicep file as **main.bicep** to your local computer.

1. Deploy the Bicep file using either Azure CLI or Azure PowerShell.

    ### [Azure CLI](#tab/azure-cli)
    ::: zone pivot="programming-language-csharp"  
    ```azurecli
    az group create --name exampleRG --location <SUPPORTED_REGION>
    az deployment group create --resource-group exampleRG --template-file main.bicep --parameters functionAppRuntime=dotnet-isolated functionAppRuntimeVersion=8.0
    ```
    ::: zone-end  
    ::: zone pivot="programming-language-java"  
    ```azurecli
    az group create --name exampleRG --location <SUPPORTED_REGION>
    az deployment group create --resource-group exampleRG --template-file main.bicep --parameters functionAppRuntime=java functionAppRuntimeVersion=17
    ```
    ::: zone-end  
    ::: zone pivot="programming-language-javascript,programming-language-typescript"  
    ```azurecli
    az group create --name exampleRG --location <SUPPORTED_REGION>
    az deployment group create --resource-group exampleRG --template-file main.bicep --parameters functionAppRuntime=node functionAppRuntimeVersion=20
    ```
    ::: zone-end  
    ::: zone pivot="programming-language-python"  
    ```azurecli
    az group create --name exampleRG --location <SUPPORTED_REGION>
    az deployment group create --resource-group exampleRG --template-file main.bicep --parameters functionAppRuntime=python functionAppRuntimeVersion=3.11
    ```
    ::: zone-end 
    ::: zone pivot="programming-language-powershell"  
    ```azurecli
    az group create --name exampleRG --location <SUPPORTED_REGION>
    az deployment group create --resource-group exampleRG --template-file main.bicep --parameters functionAppRuntime=powerShell functionAppRuntimeVersion=7.6
    ```
    ::: zone-end 
    ### [Azure PowerShell](#tab/azure-powershell)

    ::: zone pivot="programming-language-csharp"  
    ```azurepowershell
    New-AzResourceGroup -Name exampleRG -Location <SUPPORTED_REGION>
    New-AzResourceGroupDeployment -ResourceGroupName exampleRG -TemplateFile ./main.bicep -functionAppRuntime "dotnet-isolated" -functionAppRuntimeVersion "8.0"
    ```
    ::: zone-end  
    ::: zone pivot="programming-language-java"  
    ```azurepowershell
    New-AzResourceGroup -Name exampleRG -Location <SUPPORTED_REGION>
    New-AzResourceGroupDeployment -ResourceGroupName exampleRG -TemplateFile ./main.bicep -functionAppRuntime "java" -functionAppRuntimeVersion "17"
    ```
    ::: zone-end  
    ::: zone pivot="programming-language-javascript,programming-language-typescript" 
    ```azurepowershell
    New-AzResourceGroup -Name exampleRG -Location <SUPPORTED_REGION>
    New-AzResourceGroupDeployment -ResourceGroupName exampleRG -TemplateFile ./main.bicep -functionAppRuntime "node" -functionAppRuntimeVersion "20"
    ``` 
    ::: zone-end  
    ::: zone pivot="programming-language-python"  
    ```azurepowershell  
    New-AzResourceGroup -Name exampleRG -Location <SUPPORTED_REGION>
    New-AzResourceGroupDeployment -ResourceGroupName exampleRG -TemplateFile ./main.bicep -functionAppRuntime "python" -functionAppRuntimeVersion "3.11"
    ```  
    ::: zone-end 
    ::: zone pivot="programming-language-powershell" 
    ```azurepowershell  
    New-AzResourceGroup -Name exampleRG -Location <SUPPORTED_REGION>
    New-AzResourceGroupDeployment -ResourceGroupName exampleRG -TemplateFile ./main.bicep -functionAppRuntime "powershell" -functionAppRuntimeVersion "7.6"
    ``` 
    ::: zone-end 

    ---

    In this example, replace `<SUPPORTED_REGION>` with a region that [supports the Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/18_View_currently_supported_regions.md#view-currently-supported-regions>). 

    When the deployment finishes, you should see a message indicating the deployment succeeded.

## Validate the deployment

Use Azure CLI or Azure PowerShell to validate the deployment.

**Azure CLI**

```azurecli-interactive
az resource list --resource-group exampleRG
```

**Azure PowerShell**

```azurepowershell-interactive
Get-AzResource -ResourceGroupName exampleRG
```

---

## Visit function app welcome page

1. Use the output from the previous validation step to retrieve the unique name created for your function app.

1. Open a browser and enter the following URL: **\<https://<appName.azurewebsites.net\>**. Make sure to replace **<\appName\>** with the unique name created for your function app.

    When you visit the URL, you should see a page like this:

    ![Function app welcome page](<../../_media/function_app_bicep_cce939.png>)

## Clean up resources

Now that you have deployed a function app and related resources to Azure, can continue to the next step of publishing project code to your app. Otherwise, use these commands to delete the resources, when you no longer need them. 

**Azure CLI**

```azurecli-interactive
az group delete --name exampleRG
```

**Azure PowerShell**

```azurepowershell-interactive
Remove-AzResourceGroup -Name exampleRG
```

---

You can also remove resources by using the [Azure portal](https://portal.azure.com).
