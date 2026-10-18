---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_how_to_use_nat_gateway/05_Create_an_HTTP_trigger_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Control Azure Functions outbound IP with an Azure virtual network NAT gateway - Create an HTTP trigger function

[← Connect your function app to the virtual network](<04_Connect_your_function_app_to_the_v.md>) · [Create public IP →](<06_Create_public_IP.md>) · section 5/8 of [Tutorial: Control Azure Functions outbound IP with an Azure virtual network NAT gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - A step-by-step tutorial that shows you how to configure NAT for a function connected to an Azure virtual network
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. From the left menu of the **Functions** window, select **Functions**, then select **Add** from the top menu. 
 
1. From the **New Function** window, select **Http trigger** and accept the default name for **New Function**, or enter a new name. 

1. In **Code + Test**, replace the template-generated C# script (.csx) code with the following code: 

    ```csharp
    #r "Newtonsoft.Json"
    
    using System.Net;
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.Extensions.Primitives;
    using Newtonsoft.Json;
    
    public static async Task<IActionResult> Run(HttpRequest req, ILogger log)
    {
        log.LogInformation("C# HTTP trigger function processed a request.");
    
        var client = new HttpClient();
        var response = await client.GetAsync(@"https://ifconfig.me");
        var responseMessage = await response.Content.ReadAsStringAsync();
    
        return new OkObjectResult(responseMessage);
    }
    ```

    This code calls an external website that returns the IP address of the caller, which in this case is this function. This method lets you easily determine the outbound IP address being used by your function app.

Now you're ready to run the function and check the current outbound IPs.

## Verify current outbound IPs

Now, you can run the function. But first, check in the portal and see what outbound IPs are being use by the function app.  

1. In your function app, select **Properties** and review the **Outbound IP Addresses** field.

1. Now, return to your HTTP trigger function, select **Code + Test** and then **Test/Run**.

    ![Test function](<../../_media/function_code_test_23d81b.png>)

1. Select **Run** to execute the function, then switch to the **Output** and verify that IP address in the HTTP response body is one of the values from the outbound IP addresses you viewed earlier.

Now, you can create a public IP and use a NAT gateway to modify this outbound IP address.
