---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_fdbf89/05_OAuth_machine_to_machine_M2M_authe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks ODBC Driver - OAuth machine-to-machine (M2M) authentication

[← Microsoft Entra ID OAuth user-to-machine (U2M) authentication](<04_Microsoft_Entra_ID_OAuth_user_to_m.md>) · [Microsoft Entra ID OAuth machine-to-machine (M2M) authentication →](<06_Microsoft_Entra_ID_OAuth_machine_t.md>) · section 5/8 of [Authentication settings for the Databricks ODBC Driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to configure Azure Databricks authentication settings for the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

ODBC driver supports OAuth machine-to-machine (M2M) authentication for an Azure Databricks service principal. This is also known as OAuth 2.0 *client credentials* authentication.

To configure OAuth M2M or OAuth 2.0 client credentials authentication, do the following:

1. Create an Azure Databricks service principal in your Azure Databricks workspace, and create an OAuth secret for that service principal.

   To create the service principal and its OAuth secret, see [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>). Make a note of the service principal's **UUID** or **Application ID** value, and the **Secret** value for the service principal's OAuth secret.
2. Give the service principal access to your cluster or warehouse. See [Compute permissions](<../../18_Compute/clusters_manage/_index.md>) or [Manage a SQL warehouse](<../../18_Compute/create/_index.md>).

To authenticate using OAuth machine-to-machine (M2M) or OAuth 2.0 client credentials authentication, add the following configurations to your [compute settings](<../compute.md>) and any special or advanced [driver capability settings](<../capability.md>):

| Setting | Value |
| --- | --- |
| `AuthMech` | 11 |
| `Auth_Flow` | 1 |
| `Auth_Client_ID` | The service principal's **UUID**/**Application ID** value. |
| `Auth_Client_Secret` | The service principal's OAuth **Secret** value. |
| `Auth_Scope` (optional) | `all-apis` (default) |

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
Auth_Client_ID=<service-principal-application-ID>
Auth_Client_Secret=<service-principal-secret>
Auth_Scope=all-apis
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
Auth_Client_ID=<service-principal-application-ID>;
Auth_Client_Secret=<service-principal-secret>;
Auth_Scope=all-apis
```

- To get the value for `<path-to-driver>`, see [Download and install the Databricks ODBC Driver](<../download.md>).
- To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks ODBC Driver](<../compute.md>).
- Optionally, add special or advanced [driver capability settings](<../capability.md>).

For more information, see the **Client Credentials** section in the Databricks ODBC Driver Guide ([HTML](https://documentation.insightsoftware.com/simba-databricks-odbc-installation-guide/Content/ODBC/sp/Windows/Authenticating/oauth2.htm) or [PDF](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-odbc-connector-install-and-configuration-guide.pdf)).
