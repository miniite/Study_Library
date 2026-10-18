---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/openapi_apim_integrate_visual_studio/05_Publish_the_project_to_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create serverless APIs in Visual Studio using Azure Functions and API Management integration - Publish the project to Azure

[← Run and verify the API locally](<04_Run_and_verify_the_API_locally.md>) · [Configure API Management →](<06_Configure_API_Management.md>) · section 5/6 of [Create serverless APIs in Visual Studio using Azure Functions and API Management integration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Use Visual Studio to create an HTTP triggered function that uses an OpenAPI definition (formerly swagger) to expose a serverless API using API Management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can publish your project, you must have a function app in your Azure subscription. Visual Studio publishing creates a function app the first time you publish your project. It can also create an API Management instance that integrates with your function app to expose the TurbineRepair API.

1. In **Solution Explorer**, right-click the project and select **Publish** and in **Target**. Select **Azure** and then **Next**.

1. For the **Specific target**, choose **Azure Function App** to create a function app that runs on Windows. Then select **Next**.

1. In **Function Instance**, choose **+ Create a new Azure Function...**.

    ![Create a new function app instance](<../../_media/publish_new_resource_2ada0b.png>)

1. Create a new instance using the values specified in the following table:

    | Setting      | Value  | Description                                |
    | ------------ |  ------- | -------------------------------------------------- |
    | **Name** | Globally unique name | Name that uniquely identifies your new function app. Accept this name or enter a new name. Valid characters are: `a-z`, `0-9`, and `-`. |
    | **Subscription** | Your subscription | The Azure subscription to use. Accept this subscription, or select a new one from the drop-down list. |
    | **[Resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/overview)** | Name of your resource group |  The resource group in which to create your function app. Select an existing resource group from the drop-down list, or choose **New** to create a new resource group.|
    | **[Plan Type](<../../01_Overview_and_Resources/functions_scale/_index.md>)** | Flex Consumption | When you publish your project to a function app that runs in a [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>), you pay only for executions of your functions app. Other hosting plans incur higher costs. |
    | **Location** | Location of the service | Choose a **Location** in a [region](https://azure.microsoft.com/regions/) near you or other services your functions access. |
    | **[Azure Storage](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/_index.md>)** | General-purpose storage account | The Functions runtime requires an Azure Storage account. Select **New** to configure a general-purpose storage account. You can also choose an existing account that meets the [storage account requirements](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>).  |

    ![Create a new function app in Azure with Storage](<../../_media/create_function_app_with_storage_999ded.png>)

1. Select **Create** to create a function app and its related resources in Azure. Status of resource creation is shown in the lower left of the window.

1. Back in **Functions instance**, make sure that **Run from package file** is checked. Your function app is deployed by using [ZIP deployment](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>) with [run-from-package](<../../08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment.md#run-functions-from-the-deployment-package>) mode enabled. This deployment method is recommended for your functions project, since it results in better performance.

1. Select **Next**, and in the **API Management** page, also choose **+ Create new** or **Create a new instance**.

1.  Create an **API in API Management** by using values in the following table:

    | Setting      | Value  | Description                                |
    | ------------ |  ------- | -------------------------------------------------- |
    | **API name** | TurbineRepair | Name for the API. |
    | **Subscription name** | Your subscription | The Azure subscription to use. Accept this subscription or select a new one from the drop-down list. |
    | **Resource group** | Name of your resource group | Select the same resource group as your function app from the drop-down list.   |
    | **API Management service** | New instance | Select **New** to create a new API Management instance in the same location in the serverless tier. Select **OK** to create the instance.  |

    ![Create API Management instance with API](<../../_media/create_api_management_api_af7049.png>)

1. Select **Create** to create the API Management instance with the TurbineRepair API from the function integration.

1. Select **Finish** and after the publish profile creation process completes, select **Close**.

1. Verify the Publish page now says **Ready to publish**, and then select **Publish** to deploy the package containing your project files to your new function app in Azure.

    After the deployment completes, the root URL of the function app in Azure is shown in the **Publish** tab.

## Get the function access key

1. In the **Publish** tab, select the ellipses (**...**) next to **Hosting** and select **Open in Azure portal**. The function app you created is opened in the Azure portal in your default browser.

1. Under **Functions** on the **Overview page**, select > **Turbine** then select **Function keys**.

    ![Get an access key for the TurbineRepair function](<../../_media/get_function_keys_756517.png>)

1. Under **Function keys**, select the *copy to clipboard* icon next to the **default** key. You can now set this key you copied in API Management so that it can access the function endpoint.
