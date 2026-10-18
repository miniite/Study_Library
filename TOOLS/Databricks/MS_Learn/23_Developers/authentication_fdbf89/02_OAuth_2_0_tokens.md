---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_fdbf89/02_OAuth_2_0_tokens"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks ODBC Driver - OAuth 2.0 tokens

[← Microsoft Entra ID token](<01_Microsoft_Entra_ID_token.md>) · [Databricks OAuth user-to-machine (U2M) authentication →](<03_Databricks_OAuth_user_to_machine_U.md>) · section 2/8 of [Authentication settings for the Databricks ODBC Driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to configure Azure Databricks authentication settings for the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

ODBC driver 2.7.5 and above supports an OAuth 2.0 token for a Microsoft Entra ID service principal. This is also known as OAuth 2.0 *token pass-through* authentication.

- To create an OAuth 2.0 token for token pass-through authentication for a Microsoft Entra ID service principal, see [Manually generate OAuth M2M access tokens](<../oauth_m2m/_index.md>). Make a note of the service principal's OAuth `access_token` value.
- To create a Microsoft Entra ID managed service principal, see [Service principals](<../../25_Administration/service_principals.md>).

Important

ODBC driver 2.7.5 and above support using Azure Databricks OAuth secrets to create OAuth 2.0 tokens. Microsoft Entra ID secrets aren't supported.

OAuth 2.0 tokens have a default lifetime of 1 hour. To generate a new OAuth 2.0 token, repeat this process.

To authenticate using OAuth 2.0 token pass-through authentication, add the following configurations to your [compute settings](<../compute.md>) and any special or advanced [driver capability settings](<../capability.md>):

| Setting | Value |
| --- | --- |
| `AuthMech` | 11 |
| `Auth_Flow` | 0 |
| `Auth_AccessToken` | The Azure Databricks OAuth token (OAuth 2.0 token pass-through authentication doesn't support Microsoft Entra ID tokens.) |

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
Auth_AccessToken=<databricks-oauth-token>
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
Auth_AccessToken=<databricks-oauth-token>
```

- To get the value for `<path-to-driver>`, see [Download and install the Databricks ODBC Driver](<../download.md>).
- To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks ODBC Driver](<../compute.md>).
- Optionally, add special or advanced [driver capability settings](<../capability.md>).

For more information, see the **Token Pass-through** section in the Databricks ODBC Driver Guide ([HTML](https://documentation.insightsoftware.com/simba-databricks-odbc-installation-guide/Content/ODBC/sp/Windows/Authenticating/oauth2.htm) or [PDF](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-odbc-connector-install-and-configuration-guide.pdf)).
