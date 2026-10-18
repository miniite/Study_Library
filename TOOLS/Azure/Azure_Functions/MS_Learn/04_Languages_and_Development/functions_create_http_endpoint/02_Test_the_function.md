---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_create_http_endpoint/02_Test_the_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-http-endpoint"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an HTTP endpoint using Azure Functions in the portal - Test the function

[← Prerequisites + Create a function app](<01_Prerequisites_Create_a_function_ap.md>) · [Clean up resources →](<03_Clean_up_resources.md>) · section 2/3 of [Create an HTTP endpoint using Azure Functions in the portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use an HTTP trigger to create a function app with an HTTP endpoint using the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-http-endpoint](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-http-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Tip**
> The **Code + Test** functionality in the portal works even for functions that are read-only and can't be edited in the portal.

1. On the **Overview** page for your new function app, select your new HTTP triggered function in the **Functions** tab.

1. In the left menu, expand **Developer**, select **Code + Test**, and then select **Test/Run**.

1. In the **Test/Run** dialog, select **Run**. 

    An HTTP POST request is sent to your new function with a payload that contains the `name` value of `Azure`. You can also test the function by selecting **GET** for **HTTP method** and adding a `name` parameter with a value of `YOUR_NAME`. 

    >**Tip**
    >To test in an external browser, instead select **Get function URL**, copy the **default (Function key)** value, add the query string value `&name=<YOUR_NAME>` to the end of this URL, and then submit the URL in the address bar of your web browser.

1. When your function runs, trace information is written to the logs. To see the trace output, return to the **Code + Test** page in the portal and expand the **Logs** arrow at the bottom of the page. Call your function again to see the trace output written to the logs.
