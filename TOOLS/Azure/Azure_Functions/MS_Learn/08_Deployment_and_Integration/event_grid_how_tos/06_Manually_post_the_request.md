---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/event_grid_how_tos/06_Manually_post_the_request"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to work with Event Grid triggers and bindings in Azure Functions - Manually post the request

[← Create a viewer web app](<05_Create_a_viewer_web_app.md>) · [overview ↑](<_index.md>) · section 6/6 of [How to work with Event Grid triggers and bindings in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Contains various procedures for integrating Azure Event Grid and Azure Functions using triggers and bindings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos](https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run your Event Grid function locally. The `Content-Type` and `aeg-event-type` headers are required to be manually set, while and all other values can be left as default.

Use your HTTP test tool to create an HTTP POST request:

* Set a `Content-Type: application/json` header.
* Set an `aeg-event-type: Notification` header.
* Paste the RequestBin data into the request body.
* Send an HTTP POST request to the endpoint that manually starts the Event Grid trigger.
  
    ```
    http://localhost:7071/runtime/webhooks/eventgrid?functionName={FUNCTION_NAME}
    ```

The `functionName` parameter must be the name specified in the `FunctionName` attribute. 

The Event Grid trigger function executes and shows logs similar to the following example:

![Sample Event Grid trigger function logs](<../../_media/eg_output_c3bef5.png>)

## Next steps

To learn more about Event Grid with Functions, see the following articles:

+ [Azure Event Grid bindings for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_event_grid/_index.md>)
+ [Tutorial: Automate resizing uploaded images using Event Grid](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/resize-images-on-storage-blob-upload-event)
