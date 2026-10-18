---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_deploy_container/07_Verify_your_functions_on_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first containerized Azure Functions - Verify your functions on Azure

[← Create and configure a function app on Azure with the image](<06_Create_and_configure_a_function_ap.md>) · [overview ↑](<_index.md>) · section 7/7 of [Create your first containerized Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Get started by deploying your first function app from a Linux image in a container registry to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With the image deployed to your function app in Azure, you can now invoke the function through HTTP requests.

1. Run the following [`az functionapp function show`](https://learn.microsoft.com/en-us/cli/azure/functionapp/function#az-functionapp-function-show) command to get the URL of your new function:

    ```azurecli
    az functionapp function show --resource-group AzureFunctionsContainers-rg --name <APP_NAME> --function-name HttpExample --query invokeUrlTemplate 
    ```
    
    Replace `<APP_NAME>` with the name of your function app. 

2. Use the URL you just obtained to call the `HttpExample` function endpoint, appending the query string `?name=Functions`.  
2. Use the URL you just obtained to call the `HttpExample` function endpoint.

When you navigate to this URL, the browser must display similar output as when you ran the function locally.

## Clean up resources

If you want to continue working with Azure Functions using the resources you created in this article, you can leave all those resources in place. Because you created a Premium Plan for Azure Functions, you incur ongoing costs of one or two USD per day.

To avoid ongoing costs, delete the `AzureFunctionsContainers-rg` resource group to clean up all the resources in that group.

```azurecli
az group delete --name AzureFunctionsContainers-rg
```

## Next steps

> [!div class="nextstepaction"]
> [Working with custom containers and Azure Functions](<../../08_Deployment_and_Integration/functions_how_to_custom_container/_index.md>)
