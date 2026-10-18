---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/openapi_apim_integrate_visual_studio"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create serverless APIs in Visual Studio using Azure Functions and API Management integration

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Visual Studio to create an HTTP triggered function that uses an OpenAPI definition (formerly swagger) to expose a serverless API using API Management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

REST APIs are often described using an OpenAPI definition (formerly known as Swagger) file. This file contains information about operations in an API and how the request and response data for the API should be structured.

In this tutorial, you learn how to:

> [!div class="checklist"]
>
> * Create the code project in Visual Studio
> * Install the OpenAPI extension
> * Add an HTTP trigger endpoint, which includes OpenAPI definitions
> * Test function APIs locally using built-in OpenAPI functionality
> * Publish project to a function app in Azure
> * Enable API Management integration
> * Download the OpenAPI definition file

The serverless function you create provides an API that lets you determine whether an emergency repair on a wind turbine is cost-effective. Since you create both the function app and API Management instance in a consumption tier, your cost for completing this tutorial is minimal.

## Sections (read in order)

1. [Prerequisites + Create the code project](<01_Prerequisites_Create_the_code_proj.md>)
2. [Install the OpenAPI extension](<02_Install_the_OpenAPI_extension.md>)
3. [Update the function code](<03_Update_the_function_code.md>)
4. [Run and verify the API locally](<04_Run_and_verify_the_API_locally.md>)
5. [Publish the project to Azure](<05_Publish_the_project_to_Azure.md>)
6. [Configure API Management](<06_Configure_API_Management.md>)
