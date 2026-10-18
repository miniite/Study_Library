---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scenarios/05_Build_a_scalable_web_API"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions scenarios - Build a scalable web API

[← Run scheduled tasks](<04_Run_scheduled_tasks.md>) · [Build a serverless workflow →](<06_Build_a_serverless_workflow.md>) · section 5/8 of [Azure Functions scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Identify common scenarios that use Azure Functions to provide serverless compute resources in an Azure cloud-based architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An HTTP-triggered function defines an HTTP endpoint. These endpoints run function code that can connect to other services directly or by using binding extensions. You can compose the endpoints into a web-based API.

You can also use an HTTP-triggered function endpoint as a webhook integration, such as GitHub webhooks. In this way, you can create functions that process data from GitHub events. For more information, see [Azure Functions HTTP trigger](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).

![Diagram of processing an HTTP request using Azure Functions.](<../../_media/scalable_web_api_7bb72a.png>)

For examples, see these code snippets:

```csharp
[FunctionName("InsertName")]
public static async Task<IActionResult> Run(
    [HttpTrigger(AuthorizationLevel.Function, "post")] HttpRequest req,
    [CosmosDB(
        databaseName: "my-database",
        collectionName: "my-container",
        ConnectionStringSetting = "CosmosDbConnectionString")]IAsyncCollector<dynamic> documentsOut,
    ILogger log)
{
    string requestBody = await new StreamReader(req.Body).ReadToEndAsync();
    dynamic data = JsonConvert.DeserializeObject(requestBody);
    string name = data?.name;

    if (name == null)
    {
        return new BadRequestObjectResult("Please pass a name in the request body json");
    }

    // Add a JSON document to the output container.
    await documentsOut.AddAsync(new
    {
        // create a random ID
        id = System.Guid.NewGuid().ToString(),
        name = name
    });

    return new OkResult();
}
```
+ [Quickstart: Build a scalable web API using Azure Functions](<../../02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/_index.md>)
+ [Create serverless APIs in Visual Studio using Azure Functions and API Management integration](<../../03_Tutorials/openapi_apim_integrate_visual_studio/_index.md>)
+ [Expose serverless APIs from HTTP endpoints using Azure API Management](https://learn.microsoft.com/en-us/azure/azure-functions/functions-openapi-definition)

+ [Quickstart: Build a scalable web API using Azure Functions](<../../02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/_index.md>)

+ [Quickstart: Build a scalable web API using Azure Functions](<../../02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/_index.md>)

+ [Quickstart: Build a scalable web API using Azure Functions](<../../02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/_index.md>)

+ [Quickstart: Build a scalable web API using Azure Functions](<../../02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/_index.md>)

+ [Quickstart: Build a scalable web API using Azure Functions](<../../02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/_index.md>)
