---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/control_flow_azure_function_activity/02_Azure_Function_linked_service"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Function activity in Azure Data Factory - Azure Function linked service

[← Create an Azure Function activity with UI](<01_Create_an_Azure_Function_activity.md>) · [Azure Function activity →](<03_Azure_Function_activity.md>) · section 2/5 of [Azure Function activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use the Azure Function activity to run an Azure Function in an Azure Data Factory or Azure Synapse Analytics pipeline
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The return type of the Azure function has to be a valid `JObject`. (Keep in mind that [JArray](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_Linq_JArray.htm) *isn't* a `JObject`.) Any return type other than `JObject` fails and raises the user error *Response Content isn't a valid JObject*.

Function Key provides secure access to function name with each one having separate unique keys or master key within a function app. Managed identity provides secure access to the entire function app. User needs to provide key to access function name. For more information, see the function documentation for more details about [Function access key](https://learn.microsoft.com/en-us/azure/data-factory/../azure-functions/functions-bindings-http-webhook-trigger#configuration)

| **Property**     | **Description**                                              | **Required** |
| ---------------- | ------------------------------------------------------------ | ------------ |
| Type             | The type property must be set to: **AzureFunction**          | Yes          |
| Function app url | URL for the Azure Function App. Format is `https://<accountname>.azurewebsites.net`. This URL is the value under **URL** section when viewing your Function App in the Azure portal | Yes          |
| Function key     | Access key for the Azure Function. Select the **Manage** section for the respective function, and copy either the **Function Key** or the **Host key**. Find out more here: [Work with access keys](https://learn.microsoft.com/en-us/azure/data-factory/../azure-functions/function-keys-how-to) | Yes          |
| Authentication   | The authentication method used for calling the Azure Function. The supported values are [System-assigned managed identity](#system-assigned-managed-identity-authentication) or 'anonymous'.| Yes          |
| Resource ID  | The App (client) ID of the Azure Function. Switch to **Authentication** section for the respective function, and get the App (client) ID under **Identity provider**. This property is displayed when you use system-assigned managed identity. For more information, see [Configure your App Service or Azure Functions app to use Microsoft Entra login](https://learn.microsoft.com/en-us/azure/data-factory/../app-service/configure-authentication-provider-aad).| No*         |

/* The `resourceId` property is required when you use system-assigned managed identity authentication.

### System-assigned managed identity authentication

You can use system-assigned managed identity (SAMI) authentication in two ways:

- Set the Resource ID to `https://management.azure.com`. Data Factory connects to the Function App using its system-assigned managed identity and executes the function app with anonymous authentication.

- For secure environments where you don't want to use anonymous authentication, configure a Service Principal Name (SPN) as the Resource ID. The SPN must be configured correctly on the Function App:
    1. Create a [new app registration as a service principal identity.](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)
    1. In your function app, go to the **Authentication** section under **Settings** and create an **Identity provider**.
    1. Add the ADF _Application ID_ in the **Allowed requests from Specific Client Applications** section and the _Object ID_ in the **Allow requests from specific identifies** section. The application ID and Object ID can be found by following these steps:
        1. Open the [Azure portal](https://portal.azure.com)
        1. Navigate to **Enterprise applications**
        1. Search for your Azure Data Factory/Managed identity name.
        1. Copy the object and application IDs found on the table.
    
       ![Screenshot of the app registration, showing which boxes to fill out with the application ID and the object ID.](<../../_media/service_principal_authentication_ed8eaa.png>)
