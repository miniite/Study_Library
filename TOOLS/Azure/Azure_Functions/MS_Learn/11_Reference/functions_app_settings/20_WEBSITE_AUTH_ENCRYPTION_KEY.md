---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/20_WEBSITE_AUTH_ENCRYPTION_KEY"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - WEBSITE\_AUTH\_ENCRYPTION\_KEY

[← SCALE\_CONTROLLER\_LOGGING\_ENABLED](<19_SCALE_CONTROLLER_LOGGING_ENABLED.md>) · [WEBSITE\_CONTENTAZUREFILECONNECTIONSTRING →](<21_WEBSITE_CONTENTAZUREFILECONNECTION.md>) · section 20/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, Azure Functions automatically generates and manages an encryption key for each function app. When you set `WEBSITE_AUTH_ENCRYPTION_KEY`, Functions uses the specified key instead of the automatically generated key. Set this value only when you need to control the encryption key.

| Key | Sample value |
| --- | --- |
| `WEBSITE_AUTH_ENCRYPTION_KEY` | `<EncryptionKey>` |

Replace `<EncryptionKey>` with the hexadecimal or Base64 encoding of a 32-byte key. Functions uses this key to encrypt the following data:

- The function app's secret store, which contains host keys, function keys, and system keys. These *function access keys* authorize requests to HTTP-triggered functions, system webhooks, and administrative APIs. For more information, see [Function access keys](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).
- App Service authentication (Easy Auth) tokens and sessions.
- Administrative JSON Web Tokens (JWTs).

> **Important**
> Treat `WEBSITE_AUTH_ENCRYPTION_KEY` as a high-value secret. Don't reuse the key across function apps unless all the apps belong to the same trust boundary. Any app configured with the key can decrypt data protected by that key, including function access keys, authentication tokens, and sessions.
>
> App Service documents this setting as a way to support sharing authentication tokens or sessions across apps. For function apps, reuse the key only when every app configured with it is in the same trust boundary. For more information, see [Environment variables and app settings in Azure App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/reference-app-settings).
