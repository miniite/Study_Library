---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/how_to_create_function_azure_cli/12_Invoke_the_function_on_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a function in Azure from the command line - Invoke the function on Azure

[← Update the pom.xml file](<11_Update_the_pom_xml_file.md>) · [overview ↑](<_index.md>) · section 12/12 of [Quickstart: Create a function in Azure from the command line](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/12)** - Learn how to use command line tools, such as Azure Functions Core Tools, to create a function code project, create Azure resources, and publish function code to run in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because your function uses an HTTP trigger and supports GET requests, you invoke it by making an HTTP request to its URL using the function-level access key. It's easiest to execute a GET request in a browser. 

Paste the URL and access key you copied into a browser address bar. 

The endpoint URL should look something like this example:

`https://contoso-app.azurewebsites.net/api/httpexample?code=aabbccdd...`

In this case, you must also provide an access key in the query string when making a GET request to the endpoint URL. Using an access key is recommended to limit access from random clients. When making a POST request using an HTTP client, you should instead provide the access key in the `x-functions-key` header.

When you navigate to this URL, the browser should display similar output as when you ran the function locally.

## Invoke the function on Azure

After deployment completes, open the following URL in a browser to verify that the function runs in Azure:

```
https://<APP_NAME>.azurewebsites.net/api/hello
```

You should see the same `Hello from Go Worker!` response that you saw when you ran the function locally.

## Clean up resources

If you continue to the [next step](#next-steps) and add an Azure Storage queue output binding, keep all your resources in place as you'll build on what you've already done.

Otherwise, use the following command to delete the resource group and all its contained resources to avoid incurring further costs.

 # [Azure CLI](#tab/azure-cli)

```azurecli
az group delete --name AzureFunctionsQuickstart-rg
```

**Azure PowerShell**

```azurepowershell
Remove-AzResourceGroup -Name AzureFunctionsQuickstart-rg
```

---

## Clean up resources

If you continue to the [next step](#next-steps), keep all resources in place as you build on what you already created.

Otherwise, use the following command to delete the resource group and all its contained resources to avoid incurring further costs.

```azurecli
az group delete --name AzureFunctionsQuickstart-rg
```

## Next steps

> [!div class="nextstepaction"]
> [Connect to Azure Queue Storage](<../functions_add_output_binding_storage_queue_cl/_index.md>)

## Next steps

> [!div class="nextstepaction"]
> [Go developer reference guide](<../../04_Languages_and_Development/functions_reference_go/_index.md>)

For more information about developing Go functions, see the following resources:

+ [Azure Functions Go developer reference](<../../04_Languages_and_Development/functions_reference_go/_index.md>)
+ [Azure Functions Go worker samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples)
+ [Azure Functions triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>)
