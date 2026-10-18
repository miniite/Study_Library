---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/function_keys_how_to/01_Access_key_types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with access keys in Azure Functions - Access key types

[← overview](<_index.md>) · [Access key storage →](<02_Access_key_storage.md>) · section 1/5 of [Work with access keys in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about access keys in Azure Functions, including how to get and renew keys and how to use access keys when calling function endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

<a name="understand-keys"></a>

The scope of an access key and the actions it supports depend on the type of access key. 

| Key type | Key name | HTTP auth level | Description |
| ----- | ----- | ---- | ---- |
| **Function** | `default` or user defined | `function` | Allows access only to a specific function endpoint. |
| **Host** | `default` or user defined | `function` | Allows access to all function endpoints in a function app. |
| **Master** | `_master` | `admin` | Special host key that also provides administrative access to the runtime REST APIs in a function app. Because the master key grants elevated permissions in your function app, don't share this key with third parties or distribute it in native client applications. |
| **System** | Depends on the extension | n/a | Specific extensions might require a system-managed key to access webhook endpoints. System keys are designed for extension-specific function endpoints that internal components call. For example, the [Event Grid trigger](<../../05_Triggers_and_Bindings/functions_bindings_event_grid_trigger/_index.md>) requires that the subscription use a system key when calling the trigger endpoint. Durable Functions also uses system keys to call [Durable Task extension APIs](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-http-api). <br/>Only specific extensions can create system keys. You can't explicitly set their values. Like other keys, you can generate a new value for the key from the portal or by using the key APIs. | 

Each key has a name for reference. The function app and function levels each have a default key named `default`. Function keys take precedence over host keys. When two keys have the same name, the function key is always used.

The following table compares the uses for various kinds of access keys:

| Action | Scope | Key type |
| --- | --- | --- |
| Execute a function | Specific function | Function |
| Execute a function | Any function | Function or host |
| Call an `admin` endpoint | Function app | Master |
| Call Durable Task extension APIs | Function app<sup>*</sup> | System |
| Call an extension-specific webhook (internal) | Function app<sup>*</sup> | System |

<sup>*</sup>Scope determined by the extension.

## Access key requirements

In Functions, access keys are randomly generated 32-byte arrays that are encoded as URL-safe base-64 strings. While you can generate your own access keys and use them with Functions, use the default access key generation process instead.

Functions-generated access keys include special signature and checksum values that indicate the type of access key and that Azure Functions generated it. These extra components in the key make it easier to determine the source of these kinds of secrets during security scanning and other automated processes.

To allow Functions to generate your keys, don't supply the key `value` to any of the APIs that you can use to generate keys.
