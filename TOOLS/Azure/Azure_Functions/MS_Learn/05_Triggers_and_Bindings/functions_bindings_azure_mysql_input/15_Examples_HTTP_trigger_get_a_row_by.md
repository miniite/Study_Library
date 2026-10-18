---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_mysql_input/15_Examples_HTTP_trigger_get_a_row_by"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Database for MySQL input binding for Azure Functions - Examples - HTTP trigger, get a row by ID from a query string

[← Examples - HTTP trigger, get multiple rows](<14_Examples_HTTP_trigger_get_multiple.md>) · [Examples - HTTP trigger, delete rows →](<16_Examples_HTTP_trigger_delete_rows.md>) · section 15/23 of [Azure Database for MySQL input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/23)** - Learn how to use the Azure Database for MySQL input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example shows an Azure Database for MySQL input binding in a PowerShell function that [an HTTP request triggers](<../functions_bindings_http_webhook_trigger/_index.md>). The binding reads from a query filtered by a parameter from the query string and returns the row in the HTTP response.

The following example is binding data in the function.json file:

```json
{
  "bindings": [
    {
      "authLevel": "function",
      "name": "Request",
      "type": "httpTrigger",
      "direction": "in",
      "methods": [
        "get"
      ],
      "route": "getproducts/{productid}"
    },
    {
      "name": "response",
      "type": "http",
      "direction": "out"
    },
    {
      "name": "products",
      "type": "mysql",
      "direction": "in",
      "commandText": "select * from Products where ProductId= @productId",
      "commandType": "Text",
      "parameters": "MySqlConnectionString",
      "connectionStringSetting": "MySqlConnectionString"
    }
  ],
  "disabled": false
}
```

The [Configuration](#configuration) section explains these properties.

The following example is sample PowerShell code for the function in the run.ps1 file:

```powershell
using namespace System.Net

param($Request, $TriggerMetadata, $products)

Write-Host "PowerShell function with MySql Input Binding processed a request."

Push-OutputBinding -Name response -Value ([HttpResponseContext]@{
    StatusCode = [System.Net.HttpStatusCode]::OK
    Body = $products
})
```

<a id="http-trigger-delete-one-or-multiple-rows-powershell"></a>
