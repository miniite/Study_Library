---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_fdbf89/06_Microsoft_Entra_ID_OAuth_machine_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks ODBC Driver - Microsoft Entra ID OAuth machine-to-machine (M2M) authentication

[← OAuth machine-to-machine (M2M) authentication](<05_OAuth_machine_to_machine_M2M_authe.md>) · [Azure managed identities authentication →](<07_Azure_managed_identities_authentic.md>) · section 6/8 of [Authentication settings for the Databricks ODBC Driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to configure Azure Databricks authentication settings for the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

ODBC driver 2.8.2 and above supports Microsoft Entra ID OAuth machine-to-machine (M2M) authentication for a Microsoft Entra ID service principal.

To configure Entra ID OAuth machine-to-machine (M2M) authentication, do the following:

1. Create a Microsoft Entra ID managed service principal. To do this, see [Service principals](<../../25_Administration/service_principals.md>).
2. Give the service principal access to your cluster or warehouse. See [Compute permissions](<../../18_Compute/clusters_manage/_index.md>) or [Manage a SQL warehouse](<../../18_Compute/create/_index.md>).

To authenticate using Entra ID OAuth machine-to-machine (M2M), add the following configurations to your [compute settings](<../compute.md>) and any special or advanced [driver capability settings](<../capability.md>):

| Setting | Value |
| --- | --- |
| `AuthMech` | 11 |
| `Auth_Flow` | 1 |
| `Auth_Client_ID` | The service principal's application ID in Entra ID |
| `Auth_Client_Secret` | The service principal's client secret in Entra ID. This is the client secret you create in Certificates & secrets in Microsoft Entra ID. |
| `Auth_Scope` | `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d/.default` |
| `OIDCDiscoveryEndpoint` | `https://login.microsoftonline.com/<AzureTenantId>/v2.0/.well-known/openid-configuration` |

To create a DSN for non-Windows systems, use the following format:

```ini
[Databricks]
Driver=<path-to-driver>
Host=<server-hostname>
Port=443
HTTPPath=<http-path>
SSL=1
ThriftTransport=2
AuthMech=11
Auth_Flow=1
Auth_Client_ID=<entra-id-service-principal-application-ID>
Auth_Client_Secret=<entra-id-service-principal-client-secret>
Auth_Scope=2ff814a6-3304-4ab8-85cb-cd0e6f879c1d/.default
OIDCDiscoveryEndpoint=https://login.microsoftonline.com/<AzureTenantId>/v2.0/.well-known/openid-configuration
```

To create a DSN-less connection string, use the following format. This example includes line breaks for readability. Don't include these line breaks in your connection string:

```
Driver=<path-to-driver>;
Host=<server-hostname>;
Port=443;
HTTPPath=<http-path>;
SSL=1;
ThriftTransport=2;
AuthMech=11;
Auth_Flow=1;
Auth_Client_ID=<entra-id-service-principal-application-ID>>;
Auth_Client_Secret=<entra-id-service-principal-client-secret>;
Auth_Scope=2ff814a6-3304-4ab8-85cb-cd0e6f879c1d/.default;
OIDCDiscoveryEndpoint=https://login.microsoftonline.com/<AzureTenantId>/v2.0/.well-known/openid-configuration
```

- To get the value for `<path-to-driver>`, see [Download and install the Databricks ODBC Driver](<../download.md>).
- To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks ODBC Driver](<../compute.md>).
- Optionally, add special or advanced [driver capability settings](<../capability.md>).
