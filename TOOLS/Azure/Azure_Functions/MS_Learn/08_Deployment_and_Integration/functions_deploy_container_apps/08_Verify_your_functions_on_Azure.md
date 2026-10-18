---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deploy_container_apps/08_Verify_your_functions_on_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first containerized functions on Azure Container Apps - Verify your functions on Azure

[← Update application settings](<07_Update_application_settings.md>) · [overview ↑](<_index.md>) · section 8/8 of [Create your first containerized functions on Azure Container Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Get started with Azure Functions on Azure Container Apps by deploying your first function app from a Linux image in a container registry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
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

The request URL should look something like this:

`https://myacafunctionapp.kindtree-796af82b.eastus.azurecontainerapps.io/api/httpexample?name=functions`
`https://myacafunctionapp.kindtree-796af82b.eastus.azurecontainerapps.io/api/httpexample`

## Clean up resources

If you want to continue working with Azure Function using the resources you created in this article, you can leave all those resources in place. 

When you're done working with this function app deployment, delete the `AzureFunctionsContainers-rg` resource group to clean up all the resources in that group:

```azurecli
az group delete --name AzureFunctionsContainers-rg
```

## Next steps

> [!div class="nextstepaction"]  
> [Azure Container Apps hosting of Azure Functions](<../../06_Hosting_Scale_and_Networking/functions_container_apps_hosting/_index.md>)  
> [!div class="nextstepaction"]  
> [Native Azure Functions Support in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/functions-overview)  
> [!div class="nextstepaction"]  
> [Create your Native Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/functions-usage)  
> [!div class="nextstepaction"]  
> [Working with containers and Azure Functions](<../functions_how_to_custom_container/_index.md>)  
> [!div class="nextstepaction"]  
> [Help make the experience better](https://microsoft.qualtrics.com/jfe/form/SV_byFGULLJlKPh9Xw)
