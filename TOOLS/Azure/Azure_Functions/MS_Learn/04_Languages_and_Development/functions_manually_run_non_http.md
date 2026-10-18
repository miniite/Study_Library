---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_manually_run_non_http"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-manually-run-non-http"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manually run a non HTTP-triggered function

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-manually-run-non-http)

<!-- explainer:start -->
> **From Microsoft Learn** - Use an HTTP request to run a non-HTTP triggered Azure Functions
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-manually-run-non-http](https://learn.microsoft.com/en-us/azure/azure-functions/functions-manually-run-non-http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article demonstrates how to manually run a non HTTP-triggered function via specially formatted HTTP request.

In some contexts, such as during development and troubleshooting, you might need to run "on-demand" an Azure Function that is indirectly triggered. Examples of indirect triggers include [functions on a schedule](<functions_create_scheduled_function/_index.md>) or functions that run as the [result of events](<functions_create_storage_blob_triggered_funct/_index.md>).

The procedure described in this article is equivalent to using the **Test/Run** functionality of a function's **Code + Test** tab in the Azure portal. You can also use Visual Studio Code to [manually run functions](<functions_develop_vs_code/10_Run_functions.md#run-functions>).

## Prerequisites 

The examples in this article use an HTTP test tool. Make sure to choose a tool that keeps your data secure. For more information, see [HTTP test tools](<functions_develop_local/05_HTTP_test_tools.md#http-test-tools>).

## Define the request location

To run a non HTTP-triggered function, you need a way to send a request to Azure to run the function. The URL used to make this request takes a specific form.

![Define the request location: host name + folder path + function name](<../_media/azure_functions_admin_url_anatomy_5d31a0.png>)

- **Host name:** The function app's public location that is made up from the function app's name plus *azurewebsites.net* or your custom domain. When you work with [deployment slots](<../08_Deployment_and_Integration/functions_deployment_slots/_index.md>) used for staging, the host name portion is the production host name with `-<slotname>` appended to it. In the previous example, the URL would be `myfunctiondemos-staging.azurewebsites.net` for a slot named `staging`. 
- **Folder path:** To access non HTTP-triggered functions via an HTTP request, you have to send the request through the path `admin/functions`. APIs under the `/admin/` path are only accessible with authorization.
- **Function name:** The name of the function you want to run.

The following considerations apply when making requests to administrator endpoints in your function app:

+ When making requests to any endpoint under the `/admin/` path, you must supply your app's master key in the `x-functions-key` header of the request. 
+ When you run locally, authorization isn't enforced and the function's master key isn't required. You can directly [call the function](#call-the-function) omitting the `x-functions-key` header. 
+ When accessing function app endpoints in a [deployment slot](<../08_Deployment_and_Integration/functions_deployment_slots/_index.md>), make sure you use the slot-specific host name in the request URL, along with the slot-specific master key.

## Get the master key

You can get the master key from either the Azure portal or by using the Azure CLI.

> **Caution**
> Due to the elevated permissions in your function app granted by the master key, you shouldn't share this key with third parties or distribute it in an application. The key should only be sent to an HTTPS endpoint.

**Azure portal**

1. Navigate to your function app in the [Azure portal](https://portal.azure.com), select **App Keys**, and then the `_master` key.

    ![Locate the master key to copy.](<../_media/azure_portal_functions_master_key_342ca5.png>)

1. In the **Edit key** section, copy the key value to your clipboard, and then select **OK**.

    ![Copy the master key to the clipboard.](<../_media/azure_portal_functions_master_key_copy_65b5e8.png>)

**Azure CLI**

Use the [`az functionapp keys list`](https://learn.microsoft.com/en-us/cli/azure/functionapp/keys#az-functionapp-keys-list) command to view the keys, including the master key:  

```azurecli
az functionapp keys list --name "<APP_NAME>" --resource-group  "<RESOURCE_GROUP>" --slot "<STAGING_SLOT>"
```

In this example, replace `<APP_NAME>` and `<RESOURCE_GROUP>` with the name of your function app and resource group, respectively. If you aren't using a staging slot, remove the `--slot` parameter. Copy the master key value to your clipboard. 

---

## Call the function

1. In the Azure portal, navigate top your function app and choose your function.

1. Select **Code + Test**, and then select **Logs**. You see messages from the function logged here when you manually run the function from your HTTP test tool.

    ![Screenshot that shows the 'Code + Test' page with a message from the logs displayed.](<../_media/azure_portal_function_log_b1a787.png>)

1. In your HTTP test tool, use the request location you defined as the request URL, make sure that the HTTP request method is POST, and include these two request headers:

    | Key | Value |
    | --- | --- |
    | **`x-functions-key`** | The master key value pasted from the clipboard. |
    |  **`Content-Type`** | `application/json` |

1. Make sure that the POST request payload/body is `{ "input": "<TRIGGER_INPUT>" }`. The specific `<TRIGGER_INPUT>` you supply depends on the type of trigger, but it can only be a string, numeric, or boolean value. For services that use JSON payloads, such as Azure Service Bus, the test JSON payload should be escaped and serialized as a string. 

    If you don't want to pass input data to the function, you must still supply an empty dictionary `{}` as the body of the POST request. For more information, see the reference article for the specific non-HTTP trigger. 

1. Send the HTTP POST request. The response should be an HTTP 202 (Accepted) response.

1. Next, return to your function in the Azure portal. Review the logs and you see messages coming from the manual call to the function.

    ![View the logs to see the master key test results.](<../_media/azure_portal_functions_master_key_logs_692e56.png>)

The way that you access data sent to the trigger depends on the type of trigger and your function language. For more information, see the reference examples for your [specific trigger](<../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>).    

## Next steps

> [!div class="nextstepaction"]
> [Event Grid local testing with viewer web app](<../08_Deployment_and_Integration/event_grid_how_tos/04_Local_testing_with_viewer_web_app.md#local-testing-with-viewer-web-app>)
