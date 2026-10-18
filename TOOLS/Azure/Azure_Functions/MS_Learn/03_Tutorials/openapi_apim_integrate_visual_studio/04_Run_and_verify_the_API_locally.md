---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/openapi_apim_integrate_visual_studio/04_Run_and_verify_the_API_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create serverless APIs in Visual Studio using Azure Functions and API Management integration - Run and verify the API locally

[← Update the function code](<03_Update_the_function_code.md>) · [Publish the project to Azure →](<05_Publish_the_project_to_Azure.md>) · section 4/6 of [Create serverless APIs in Visual Studio using Azure Functions and API Management integration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Use Visual Studio to create an HTTP triggered function that uses an OpenAPI definition (formerly swagger) to expose a serverless API using API Management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you run the function, the OpenAPI endpoints make it easy to try out the function locally using a generated page. You don't need to provide function access keys when running locally.

1. Press F5 to start the project. When Functions runtime starts locally, a set of OpenAPI and Swagger endpoints are shown in the output, along with the function endpoint.  

1. In your browser, open the RenderSwaggerUI endpoint, which should look like `http://localhost:7071/api/swagger/ui`. A page is rendered, based on your OpenAPI definitions.

1. Select **POST** > **Try it out**, enter values for `hours` and `capacity` either as query parameters or in the JSON request body, and select **Execute**.

    ![Swagger UI for testing the TurbineRepair API](<../../_media/swagger_ui_post_ab4539.png>)

1. When you enter integer values like 6 for `hours` and 2500 for `capacity`, you get a JSON response that looks like the following example:

    ![Response JSON data from the TurbineRepair function.](<../../_media/swagger_ui_response_c9eeed.png>)

Now you have a function that determines the cost-effectiveness of emergency repairs. Next, you publish your project and API definitions to Azure.
