---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_fdbf89/01_Microsoft_Entra_ID_token"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks ODBC Driver - Microsoft Entra ID token

[← overview](<_index.md>) · [OAuth 2.0 tokens →](<02_OAuth_2_0_tokens.md>) · section 1/8 of [Authentication settings for the Databricks ODBC Driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to configure Azure Databricks authentication settings for the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

ODBC driver 2.6.15 and above supports Microsoft Entra ID tokens for an Azure Databricks user or a Microsoft Entra ID service principal.

To create a Microsoft Entra ID access token, do the following:

- For an Azure Databricks user, use the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli). See [Get Microsoft Entra ID tokens manually](<../aad_token_manual/_index.md>).
- For a Microsoft Entra ID service principal, see [Get tokens for service principals](<../aad_token_manual/02_Get_tokens_for_service_principals.md#get-tokens-for-service-principals>). To create a Microsoft Entra ID managed service principal, see [Service principals](<../../25_Administration/service_principals.md>).

Microsoft Entra ID access tokens have a default lifetime of about one hour. Refresh an access token programmatically for an existing session without breaking the connection by running the code in [Refresh tokens](<../aad_token_manual/04_Refresh_tokens.md#refresh-tokens>). For instructions, see [Using OAuth 2.0](https://documentation.insightsoftware.com/simba-databricks-odbc-installation-guide/Content/ODBC/sp/Windows/Authenticating/oauth2.htm) in the Databricks ODBC Driver Guide.

To authenticate using a Microsoft Entra ID token, add the following configurations to your [compute settings](<../compute.md>) and any special or advanced [driver capability settings](<../capability.md>):

| Setting | Value |
| --- | --- |
| `AuthMech` | 11 |
| `Auth_Flow` | 0 |
| `Auth_AccessToken` | The Microsoft Entra ID token |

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
Auth_Flow=0
Auth_AccessToken=<microsoft-entra-id-token>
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
Auth_Flow=0;
Auth_AccessToken=<microsoft-entra-id-token>
```

- To get the value for `<path-to-driver>`, see [Download and install the Databricks ODBC Driver](<../download.md>).
- To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks ODBC Driver](<../compute.md>).
- Optionally, add special or advanced [driver capability settings](<../capability.md>).

For more information, see the **Token Pass-through** section in the Databricks ODBC Driver Guide ([HTML](https://documentation.insightsoftware.com/simba-databricks-odbc-installation-guide/Content/ODBC/sp/Windows/Authenticating/oauth2.htm) or [PDF](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-odbc-connector-install-and-configuration-guide.pdf)).

### Service principals with Azure roles

If your Microsoft Entra ID service principal has an Azure role on the workspace resource in Azure but isn't in the Azure Databricks workspace, you must set additional HTTP headers in your ODBC connection. The Databricks ODBC Driver supports adding headers using the format `http.header.[HeaderKey]=[HeaderValue]`.

Set the following required headers from [Service principals with Azure role](<../aad_token_manual/03_Use_tokens_with_Databricks_APIs.md#service-principals-with-azure-role>) in your DSN or DSN-less connection string:

- `http.header.X-Databricks-Azure-SP-Management-Token=<management-access-token>`
- `http.header.X-Databricks-Azure-Workspace-Resource-Id=<workspace-resource-id>`

To get the management token, see [Service principals with Azure role](<../aad_token_manual/03_Use_tokens_with_Databricks_APIs.md#service-principals-with-azure-role>). To get the workspace resource ID, see [Azure managed identities authentication](<_index.md>).
