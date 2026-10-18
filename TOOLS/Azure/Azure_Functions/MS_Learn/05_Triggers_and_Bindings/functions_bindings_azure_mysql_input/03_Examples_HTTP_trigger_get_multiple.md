---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_mysql_input/03_Examples_HTTP_trigger_get_multiple"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Database for MySQL input binding for Azure Functions - Examples - HTTP trigger, get multiple rows from a route parameter

[← Examples - HTTP trigger, get a row by ID from a query string](<02_Examples_HTTP_trigger_get_a_row_by.md>) · [Examples - HTTP trigger, delete rows →](<04_Examples_HTTP_trigger_delete_rows.md>) · section 3/23 of [Azure Database for MySQL input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/23)** - Learn how to use the Azure Database for MySQL input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example shows a [C# function](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) that retrieves rows that the query returned. The function is [triggered by an HTTP request](<../functions_bindings_http_webhook_trigger/_index.md>) that uses route data to specify the value of a query parameter. That parameter is used to filter the `Product` records in the specified query.

```cs
using System.Collections.Generic;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Extensions.MySql;
using Microsoft.Azure.Functions.Worker.Http;
using AzureMySqlSamples.Common;
 
namespace AzureMySqlSamples.InputBindingIsolatedSamples
{
    public static class GetProducts
    {
        [Function(nameof(GetProducts))]
        public static IEnumerable<Product> Run(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", Route = "getproducts")]
            HttpRequestData req,
            [MySqlInput("select * from Products",
                "MySqlConnectionString")]
            IEnumerable<Product> products)
        {
            return products;
        }
    }
}
```

<a id="http-trigger-delete-one-or-multiple-rows-c-oop"></a>
