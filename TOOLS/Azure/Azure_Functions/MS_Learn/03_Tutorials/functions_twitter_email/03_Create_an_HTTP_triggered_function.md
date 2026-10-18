---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_twitter_email/03_Create_an_HTTP_triggered_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create a function to integrate with Azure Logic Apps - Create an HTTP-triggered function

[← Create the function app](<02_Create_the_function_app.md>) · [Create a logic app →](<04_Create_a_logic_app.md>) · section 3/7 of [Tutorial: Create a function to integrate with Azure Logic Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Create a function integrate with Azure Logic Apps and Foundry Tools. The resulting workflow categorizes tweet sentiments sends email notifications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email](https://learn.microsoft.com/en-us/azure/azure-functions/functions-twitter-email); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. From the left menu of the _Functions_ window, select **Functions**.

1. Select **Add** from the top menu and enter the following values.

    | Setting | Value | Remarks |
    | ------- | ----- | ------- |
    | Development environment | **Develop in portal** | |
    | Template | **HTTP Trigger** | |
    | New Function | **TweetSentimentFunction** | This is the name of your function. |
    | Authorization level | **Function** | |

1. Select the **Add** button.

1. Select the **Code + Test** button.

1. Paste the following code in the code editor window.

    ```csharp
    #r "Newtonsoft.Json"
    
    using System;
    using System.Net;
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.Extensions.Logging;
    using Microsoft.Extensions.Primitives;
    using Newtonsoft.Json;
    
    public static async Task<IActionResult> Run(HttpRequest req, ILogger log)
    {
    
        string requestBody = String.Empty;
        using (StreamReader streamReader =  new  StreamReader(req.Body))
        {
            requestBody = await streamReader.ReadToEndAsync();
        }
    
        dynamic score = JsonConvert.DeserializeObject(requestBody);
        string value = "Positive";
    
        if(score < .3)
        {
            value = "Negative";
        }
        else if (score < .6) 
        {
            value = "Neutral";
        }
    
        return requestBody != null
            ? (ActionResult)new OkObjectResult(value)
           : new BadRequestObjectResult("Pass a sentiment score in the request body.");
    }
    ```

    A sentiment score is passed into the function, which returns a category name for the value.

1. Select the **Save** button on the toolbar to save your changes.

    > **Note**
    > To test the function, select **Test/Run** from the top menu. On the _Input_ tab, enter a value of `0.9` in the _Body_ input box, and then select **Run**. Verify that a value of _Positive_ is returned in the _HTTP response content_ box in the _Output_ section.

Next, create a logic app that integrates with Azure Functions, X, and the Foundry Tools API.
