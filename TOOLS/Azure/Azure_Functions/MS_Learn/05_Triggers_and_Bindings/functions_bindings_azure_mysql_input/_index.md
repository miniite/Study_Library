---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_mysql_input"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Database for MySQL input binding for Azure Functions

**Learn page, split into 23 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Azure Database for MySQL input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a function runs, the Azure Database for MySQL input binding retrieves data from a database and passes it to the input parameter of the function.

For information on setup and configuration, see the [overview](<../functions_bindings_azure_mysql.md>).

> **Important**
> This article uses tabs to support multiple versions of the Node.js programming model. The v4 model is generally available and is designed to have a more flexible and intuitive experience for JavaScript and TypeScript developers. For more details about how the v4 model works, refer to the [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node). To learn more about the differences between v3 and v4, refer to the [migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-node-upgrade-v4).

## Sections (read in order)

1. [Examples](<01_Examples.md>)
2. [Examples - HTTP trigger, get a row by ID from a query string](<02_Examples_HTTP_trigger_get_a_row_by.md>)
3. [Examples - HTTP trigger, get multiple rows from a route parameter](<03_Examples_HTTP_trigger_get_multiple.md>)
4. [Examples - HTTP trigger, delete rows](<04_Examples_HTTP_trigger_delete_rows.md>)
5. [Examples - HTTP trigger, get a row by ID from a query string](<05_Examples_HTTP_trigger_get_a_row_by.md>)
6. [Examples - HTTP trigger, get multiple rows from a route parameter](<06_Examples_HTTP_trigger_get_multiple.md>)
7. [Examples - HTTP trigger, delete rows](<07_Examples_HTTP_trigger_delete_rows.md>)
8. [Examples - HTTP trigger, get multiple rows](<08_Examples_HTTP_trigger_get_multiple.md>)
9. [Examples - HTTP trigger, get a row by ID from a query string](<09_Examples_HTTP_trigger_get_a_row_by.md>)
10. [Examples - HTTP trigger, delete rows](<10_Examples_HTTP_trigger_delete_rows.md>)
11. [Examples - HTTP trigger, get multiple rows](<11_Examples_HTTP_trigger_get_multiple.md>)
12. [Examples - HTTP trigger, get a row by ID from a query string](<12_Examples_HTTP_trigger_get_a_row_by.md>)
13. [Examples - HTTP trigger, delete rows](<13_Examples_HTTP_trigger_delete_rows.md>)
14. [Examples - HTTP trigger, get multiple rows](<14_Examples_HTTP_trigger_get_multiple.md>)
15. [Examples - HTTP trigger, get a row by ID from a query string](<15_Examples_HTTP_trigger_get_a_row_by.md>)
16. [Examples - HTTP trigger, delete rows](<16_Examples_HTTP_trigger_delete_rows.md>)
17. [Examples - HTTP trigger, get multiple rows](<17_Examples_HTTP_trigger_get_multiple.md>)
18. [Examples - HTTP trigger, get a row by ID from a query string](<18_Examples_HTTP_trigger_get_a_row_by.md>)
19. [Examples - HTTP trigger, delete rows](<19_Examples_HTTP_trigger_delete_rows.md>)
20. [Attributes](<20_Attributes.md>)
21. [Annotations](<21_Annotations.md>)
22. [Configuration](<22_Configuration.md>)
23. [Configuration](<23_Configuration.md>)
