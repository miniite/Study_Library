---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_data_explorer_input/10_Examples_HTTP_trigger_get_multiple"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-data-explorer-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Explorer input bindings for Azure Functions (preview) - Examples - HTTP trigger, get multiple rows

[← Examples - HTTP trigger, get row by name from query string](<09_Examples_HTTP_trigger_get_row_by_n.md>) · [Examples - HTTP trigger, get row by ID from query string →](<11_Examples_HTTP_trigger_get_row_by_I.md>) · section 10/15 of [Azure Data Explorer input bindings for Azure Functions (preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/15)** - Understand how to use Azure Data Explorer input bindings for Azure Functions and query data from Azure Data Explorer.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-data-explorer-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-data-explorer-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example shows an Azure Data Explorer input binding in a *function.json* file and a Python function that reads from a query and returns the results in the HTTP response.

The following binding data is in the *function.json* file:

```json
{
  "scriptFile": "__init__.py",
  "bindings": [
    {
      "authLevel": "Anonymous",
      "type": "httpTrigger",
      "direction": "in",
      "name": "req",
      "methods": [
        "get"
      ],
      "route": "getproducts/{productId}"
    },
    {
      "type": "http",
      "direction": "out",
      "name": "$return"
    },
    {
      "name": "productsdb",
      "type": "kusto",
      "database": "sdktestsdb",
      "direction": "in",
      "kqlCommand": "declare query_parameters (productId:long);Products | where ProductID == productId",
      "kqlParameters": "@productId={Query.productId}",
      "connection": "KustoConnectionString"
    }
  ]
}
```

The [configuration](#configuration) section explains these properties.

The following snippet is sample Python code:

```python
import azure.functions as func
from Common.product import Product

def main(req: func.HttpRequest, products: str) -> func.HttpResponse:
    return func.HttpResponse(
        products,
        status_code=200,
        mimetype="application/json"
    )
```

<a id="http-trigger-look-up-id-from-query-string-python"></a>
