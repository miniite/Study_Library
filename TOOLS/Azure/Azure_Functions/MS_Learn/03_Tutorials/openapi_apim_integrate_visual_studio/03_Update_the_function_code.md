---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/openapi_apim_integrate_visual_studio/03_Update_the_function_code"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create serverless APIs in Visual Studio using Azure Functions and API Management integration - Update the function code

[← Install the OpenAPI extension](<02_Install_the_OpenAPI_extension.md>) · [Run and verify the API locally →](<04_Run_and_verify_the_API_locally.md>) · section 3/6 of [Create serverless APIs in Visual Studio using Azure Functions and API Management integration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Use Visual Studio to create an HTTP triggered function that uses an OpenAPI definition (formerly swagger) to expose a serverless API using API Management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The function uses an HTTP trigger that takes two parameters:

| Parameter name | Description|
| ---- | ---- |
| *hours* | The estimated time to make a turbine repair, up to the nearest whole hour. |
| *capacity* | The capacity of the turbine, in kilowatts. |

The function then calculates how much a repair costs, and how much revenue the turbine could make in a 24-hour period. Parameters are supplied either in the query string or in the payload of a POST request.

In the Turbine.cs project file, replace the contents of the class generated from the HTTP trigger template with the following code, which depends on your process model:

 ### [Isolated worker model](#tab/isolated-process)

**In-process model**

---

This function code returns a message of `Yes` or `No` to indicate whether an emergency repair is cost-effective. It also returns the revenue opportunity that the turbine represents and the cost to fix the turbine.
