---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_http_webhook_output"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions HTTP output bindings

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-output)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to return HTTP responses in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

HTTP-triggered functions use HTTP output to respond to the HTTP request sender. In most languages, this output is represented as an HTTP output binding. In Go, HTTP responses are written directly with the `http.ResponseWriter` passed to your HTTP trigger handler rather than with a separate output binding configuration.

The default return value for an HTTP-triggered function is `HTTP 204 No Content` with an empty body.

## Attribute

**Isolated worker model**

A return value attribute isn't required when using [HttpResponseData]. However, when using a [ASP.NET Core integration](<../04_Languages_and_Development/dotnet_isolated_process_guide/14_HTTP_trigger.md#aspnet-core-integration>) and [multi-binding output objects](<../04_Languages_and_Development/dotnet_isolated_process_guide/13_Bindings.md#multiple-output-bindings>), the `[HttpResultAttribute]` attribute should be applied to the object property. The attribute takes no parameters. To learn more, see [Usage](#usage).

**In-process model**

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

A return value attribute isn't required for a [class library](<../04_Languages_and_Development/functions_dotnet_class_library/_index.md>). C# script instead uses a function.json configuration file as described in the [C# scripting guide](<../04_Languages_and_Development/functions_reference_csharp/_index.md>). To learn more, see [Usage](#usage).

---

## Annotations

In the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), use the [HttpOutput](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.httpoutput) annotation to define an output variable other than the default variable returned by the function. This annotation supports the following settings:

+ [dataType](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.httpoutput.datatype)
+ [name](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.httpoutput.name)

> **Important**
> This article uses tabs to support multiple versions of the Node.js programming model. The v4 model is generally available and is designed to have a more flexible and intuitive experience for JavaScript and TypeScript developers. For more details about how the v4 model works, refer to the [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node). To learn more about the differences between v3 and v4, refer to the [migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-node-upgrade-v4).

## Configuration

**Model v4**

The `options` object passed to the `output.http()` method currently doesn't support any properties for model v4.

**Model v3**

The following table explains the binding configuration properties that you set in the *function.json* file.

| Property | Description |
|---------|---------|
| **type** |Must be set to `http`. |
| **direction** | Must be set to `out`. |
| **name** | The variable name used in function code for the response, or `$return` to use the return value. |

---

## Configuration

The following table explains the binding configuration properties that you set in the *function.json* file.

|Property  |Description  |
|---------|---------|
| **type** |Must be set to `http`. |
| **direction** | Must be set to `out`. |
| **name** | The variable name used in function code for the response, or `$return` to use the return value. |

In Go, HTTP output is handled through the standard `http.ResponseWriter` that's passed to your HTTP trigger handler. You write your response directly using the writer. No separate output binding configuration is needed.

```go
func hello(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusOK)
    fmt.Fprintf(w, `{"message": "Hello from Go!"}`)
}
```

## Usage

To send an HTTP response, use the language-standard response patterns. 

In .NET, the response type depends on the C# mode:

**Isolated worker model**

The HTTP triggered function returns an object of one of the following types:

- [IActionResult]<sup>1</sup> (or `Task<IActionResult>`)
- [HttpResponse]<sup>1</sup> (or `Task<HttpResponse>`)
- [HttpResponseData] (or `Task<HttpResponseData>`)
- JSON serializable types representing the response body for a `200 OK` response.

<sup>1</sup> This type is only available when using  [ASP.NET Core integration](<../04_Languages_and_Development/dotnet_isolated_process_guide/14_HTTP_trigger.md#aspnet-core-integration>).

When one of these types is used as part of [multi-binding output objects](<../04_Languages_and_Development/dotnet_isolated_process_guide/13_Bindings.md#multiple-output-bindings>), the `[HttpResult]` attribute should be applied to the object property. The attribute takes no parameters.

[IActionResult]: /dotnet/api/microsoft.aspnetcore.mvc.iactionresult
[HttpResponse]: /dotnet/api/microsoft.aspnetcore.http.httpresponse

**In-process model**

The HTTP triggered function returns a type of [IActionResult] or `Task<IActionResult>`.

---

For Java, use an [HttpResponseMessage.Builder](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.httpresponsemessage.builder) to create a response to the HTTP trigger. To learn more, see [HttpRequestMessage and HttpResponseMessage](<../04_Languages_and_Development/functions_reference_java/09_Bindings.md#httprequestmessage-and-httpresponsemessage>).

For example responses, see the [trigger examples](<functions_bindings_http_webhook_trigger/01_Example.md#example>).

## Next steps

- [Run a function from an HTTP request](<functions_bindings_http_webhook_trigger/_index.md>)

[HttpResponseData]: /dotnet/api/microsoft.azure.functions.worker.http.httpresponsedata
