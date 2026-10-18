---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/event_grid_how_tos/02_Obtain_the_system_key"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to work with Event Grid triggers and bindings in Azure Functions - Obtain the system key

[← Create an event subscription](<01_Create_an_event_subscription.md>) · [Create the subscription →](<03_Create_the_subscription.md>) · section 2/6 of [How to work with Event Grid triggers and bindings in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Contains various procedures for integrating Azure Event Grid and Azure Functions using triggers and bindings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos](https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The URL endpoint you construct includes a system key value. The system key is an authorization key, specific to the Event Grid webhook, that must be included in a request to the endpoint URL for an Event Grid trigger. The following section explains how to get the system key.

You can also get the master key for your function app from **Functions** > **App keys** in the portal.

> **Caution**
> The master key provides administrator access to your function app. Don't share this key with third parties or distribute it in native client applications.

For more information, see [Work with access keys in Azure Functions](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).

You can get the system key from your function app by using the following administrator APIs (HTTP GET):

```
http://{functionappname}.azurewebsites.net/admin/host/systemkeys/eventgrid_extension?code={masterkey}
```

This REST API is an administrator API, so it requires your function app [master key](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>). Don't confuse the system key (for invoking an Event Grid trigger function) with the master key (for performing administrative tasks on the function app). When you subscribe to an Event Grid topic, be sure to use the system key. 

Here's an example of the response that provides the system key:

```
{
  "name": "eventgridextensionconfig_extension",
  "value": "{the system key for the function}",
  "links": [
    {
      "rel": "self",
      "href": "{the URL for the function, without the system key}"
    }
  ]
}
```
