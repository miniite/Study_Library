---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/16_Usage_Working_with_client_identiti"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions HTTP trigger - Usage - Working with client identities

[← Usage - Calling HTTP streams](<15_Usage_Calling_HTTP_streams.md>) · [Usage - Authorization level →](<17_Usage_Authorization_level.md>) · section 16/21 of [Azure Functions HTTP trigger](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/21)** - Learn how to call an Azure Function via HTTP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your function app is using [App Service Authentication / Authorization](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-authentication-authorization), you can view information about authenticated clients from your code. This information is available as [request headers injected by the platform](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-authentication-user-identities#access-user-claims-in-app-code).

You can also read this information from binding data. 

> **Note**
> Access to authenticated client information is currently only available for .NET languages.

Information regarding authenticated clients is available as a [ClaimsPrincipal], which is available as part of the request context as shown in the following example:

**Isolated worker model**

The authenticated user is available via [HTTP Headers](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-authentication-user-identities#access-user-claims-in-app-code).

**In-process model**

```csharp
using System.Net;
using Microsoft.AspNetCore.Mvc;
using System.Security.Claims;

public static IActionResult Run(HttpRequest req, ILogger log)
{
    ClaimsPrincipal identities = req.HttpContext.User;
    // ...
    return new OkObjectResult();
}
```

Alternatively, the ClaimsPrincipal can simply be included as an extra parameter in the function signature:

```csharp
using System.Net;
using Microsoft.AspNetCore.Mvc;
using System.Security.Claims;
using Newtonsoft.Json.Linq;

public static void Run(JObject input, ClaimsPrincipal principal, ILogger log)
{
    // ...
    return;
}
```
---

The authenticated user is available via [HTTP Headers](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-authentication-user-identities#access-user-claims-in-app-code).
