---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_connectors_overview/06_Authenticate_your_functions_to_a_c"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use managed connectors in Azure Functions - Authenticate your functions to a connector namespace

[← Connector-based triggers](<05_Connector_based_triggers.md>) · [Using connectors in your code →](<07_Using_connectors_in_your_code.md>) · section 6/8 of [Use managed connectors in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how Azure Functions integrates with Azure Connector Namespace so that you can create managed connectors to interact with services like Office 365, Teams, and SharePoint and respond to events in these services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Note**
> This section covers authentication between the connector namespace and your function app. For how the connector namespace authenticates to upstream services (Microsoft 365, Teams, SharePoint), see [Azure connectors overview](https://learn.microsoft.com/en-us/connectors/overview).

The default authentication model uses a shared system key (`connector_extension`) that the connector namespace presents on each callback. However, shared keys can't be scoped per-trigger and require coordinated rotation between the function app and connector namespace. For production workloads, instead use [App Service built-in authentication](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-authentication-authorization) (also called Easy Auth) with a managed identity.

In this pattern, the connector namespace uses its own system-assigned or [user-assigned managed identity](https://learn.microsoft.com/en-us/azure/azure-functions/../active-directory/managed-identities-azure-resources/overview) to request an Entra ID token for every callback. The function app validates that token including its audience, issuer, and the caller's object ID before any request reaches the Functions host. No shared keys, no client secrets, anywhere.

For an end-to-end working example, see this repository: [functions-connectors-net-builtinauth](https://github.com/Azure-Samples/functions-connectors-net-builtinauth).

### Function app configuration

Built-in authentication runs at the App Service worker boundary, before the Functions runtime gets the request. You configure it through the [`authsettingsV2` ARM property](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-authentication-file-based) or its equivalent in Bicep.

| Setting | Purpose |
| --- | --- |
| **`requireAuthentication: true`** | Rejects any request without a valid token (returns 401). |
| **`identityProviders.azureActiveDirectory.enabled: true`** | [Validates Entra ID tokens](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-authentication-provider-aad). |
| **`registration.clientId`** | The app (client) ID of the Entra app registration that built-in authentication validates tokens against. |
| **`registration.openIdIssuer`** | The issuer URL for your tenant: `https://login.microsoftonline.com/{tenantId}/v2.0`. |
| **`validation.allowedAudiences`** | The Entra app's client ID and identifier URI. Tokens must carry one of these audiences in the `aud` claim. |
| **`validation.defaultAuthorizationPolicy.allowedPrincipals.identities`** | The object (principal) IDs of the managed identities allowed to call the function. Only the connector namespace's managed identity should be listed here. Any token with a different `oid` claim gets a 403. |

The function app also needs a user-assigned managed identity [federated to the Entra app registration](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation). Built-in authentication uses that [federated identity credential](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust-user-assigned-managed-identity) (FIC) to mint client assertions for the Entra app without storing a client secret. The bicep pattern sets `clientSecretSettingName` to an app setting that holds the user-assigned MI's client ID, telling built-in auth to use FIC instead of a secret.

Since built-in authentication already validates every request, you can disable the redundant system-key check in `host.json`, which would look like this JSON fragment:

```json
{
    ...
    "extensions": {
        "connector": {
            "system": {
                "webhookAuthorizationLevel": "Anonymous"
            }
        }
    }
}
```

### Connector namespace configuration

Your connector namespace must have a system-assigned or user-assigned managed identity enabled and attached. When you create the trigger configuration, specify `authentication.type = ManagedServiceIdentity` and `authentication.identity = <resource-id-of-managed-identity>` for a user-assigned identity or omit `identity` for a system-assigned identity. Also specify `authentication.audience = <entra-app-client-id>` so the connector runtime knows which audience to request in the token.

The connector runtime uses that managed identity to generate an Entra ID token on every callback. In this token, `iss` (issuer) is your tenant, `aud` (audience) is the Entra app client ID, and `oid` (object ID) is the principal ID of the identity. Built-in authentication validates all three.

The connector namespace resource also needs access to the connection, such as an `office365` connection. Grant this access through an access policy that lists the managed identity's principal ID. The sample bicep file shows the full configuration for both the namespace identity and the connection access policy.

### What's enforced

Built-in authentication validates tokens in order:

1. **Token presence** - Missing or expired token → **401**
1. **Signature** - Verified against the issuer's JWKS for your tenant
1. **`iss` (issuer)** - Must match `openIdIssuer`
1. **`aud` (audience)** - Must be in `allowedAudiences`
1. **`oid` (object/principal ID)** - Must match one of the identities in `allowedPrincipals.identities`. Any other identity → **403**

Because this check runs at the App Service edge, your function code never sees a request that didn't come from the connector namespace's managed identity. You don't need any application code for the access check.

### Authentication flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Connector namespace                                            │
│  • System-assigned or user-assigned managed identity enabled    │
│  • Trigger config: authentication.type = ManagedServiceIdentity │
│                    authentication.audience = <Entra app ID>     │
│                    callbackUrl = https://<func>/runtime/…       │
└────────────────────────┬───────────────────────────────────────┘
                         │
                         │  POST callbackUrl
                         │  Authorization: Bearer <AAD token>
                         │     iss = your tenant
                         │     aud = Entra app clientId
                         │     oid = managed identity principalId
                         ▼
┌──────────────────────────────────────────────────────────────┐
│  Function App                                                │
│                                                              │
│   ┌──────────────────────────────────────────────────────┐   │
│   │ Built-in authentication  (App Service edge)          │   │
│   │   • Validates signature, iss, aud, exp               │   │
│   │   • Checks oid ∈ allowedPrincipals.identities        │   │
│   │   → No token  → 401                                  │   │
│   │   → Wrong oid → 403                                  │   │
│   └────────────────────┬─────────────────────────────────┘   │
│                        │ pass                                │
│                        ▼                                     │
│   ┌──────────────────────────────────────────────────────┐   │
│   │ /runtime/webhooks/connector                          │   │
│   │   (webhookAuthorizationLevel = Anonymous)            │   │
│   └────────────────────┬─────────────────────────────────┘   │
│                        ▼                                     │
│   ┌──────────────────────────────────────────────────────┐   │
│   │ Your function(payload)                               │   │
│   └──────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
                         ▲
                         │ FIC (federated identity credential)
         ┌───────────────┴────────────────┐
         │  Entra app registration         │
         │  (federated to function-app MI) │
         └─────────────────────────────────┘
```

### Related content

- [Authentication and authorization in Azure App Service and Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-authentication-authorization)
- [Configure your App Service or Azure Functions app to use Microsoft Entra sign-in](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-authentication-provider-aad)
- [File-based configuration in Azure App Service authentication](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-authentication-file-based)
- [Workload identity federation in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [Managed identities for Azure resources](https://learn.microsoft.com/en-us/azure/azure-functions/../active-directory/managed-identities-azure-resources/overview)
