---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/openapi_apim_integrate_visual_studio/06_Configure_API_Management"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create serverless APIs in Visual Studio using Azure Functions and API Management integration - Configure API Management

[← Publish the project to Azure](<05_Publish_the_project_to_Azure.md>) · [overview ↑](<_index.md>) · section 6/6 of [Create serverless APIs in Visual Studio using Azure Functions and API Management integration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Use Visual Studio to create an HTTP triggered function that uses an OpenAPI definition (formerly swagger) to expose a serverless API using API Management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In the function app page, expand **API** and select **API Management**.

1. If the function app isn't already connected to the new API Management instance, select it under **API Management**, select **API** > **OpenAPI Document on Azure Functions**, make sure **Import functions** is checked, and select **Link API**. Make sure that only **TurbineRepair** is selected for import and then **Select**. 

1. Select **Go to API Management** at the top of the page, and in the API Management instance, expand **APIs**.

1. Under **APIs** > **All APIs**, select **OpenAPI Document on Azure Functions** > **POST Run**. Then under **Inbound processing** select **Add policy** > **Set query parameters**.

1. Below **Inbound processing**, in **Set query parameters**, type `code` for **Name**, select **+Value**, paste in the copied function key, and select **Save**. API Management includes the function key when it passes calls through to the function endpoint.

    ![Provide Function credentials to the API inbound processing rule](<../../_media/inbound_processing_rule_c3060c.png>)

Now that the function key is set, you can call the `turbine` API endpoint to verify that it works when hosted in Azure.

## Verify the API in Azure

1. In the API, select the **Test** tab, and then **POST Run**. Enter the following code in the **Request body** > **Raw**, and select **Send**:

    ```json
    {
        "hours": "6",
        "capacity": "2500"
    }
    ```

    ![OpenAPI test page in the API Management API](<../../_media/api_management_test_function_api_e0daa6.png>)

    As before, you can also provide the same values as query parameters.

1. Select **Send**, and then view the **HTTP response** to verify the same results are returned from the API.

## Download the OpenAPI definition

If your API works as expected, you can download the OpenAPI definition for the new hosted APIs from API Management.

1. Under **APIs**, select **OpenAPI Document on Azure Functions**, select the ellipses (**...**), and select **Export**.

   ![Download OpenAPI definition](<../../_media/download_definition_d33ccf.png>)

2. Choose the means of API export, including OpenAPI files in various formats. You can also [export APIs from Azure API Management to the Power Platform](https://learn.microsoft.com/en-us/azure/azure-functions/../api-management/export-api-power-platform).

## Clean up resources

In the preceding steps, you created Azure resources in a resource group. If you don't expect to need these resources in the future, you can delete them by deleting the resource group.

From the Azure portal menu or **Home** page, select **Resource groups**. Then, on the **Resource groups** page, select the group you created.

On the **myResourceGroup** page, make sure that the listed resources are the ones you want to delete.

Select **Delete resource group**, type the name of your group in the text box to confirm, and then select **Delete**.

## Next steps

You've used Visual Studio 2022 to create a function that's self-documenting because of the [OpenAPI Extension](https://github.com/Azure/azure-functions-openapi-extension) and integrated with API Management. You can now refine the definition in API Management in the portal. You can also [learn more about API Management](https://learn.microsoft.com/en-us/azure/azure-functions/../api-management/api-management-key-concepts).

> [!div class="nextstepaction"]
> [Edit the OpenAPI definition in API Management](https://learn.microsoft.com/en-us/azure/azure-functions/../api-management/edit-api)
