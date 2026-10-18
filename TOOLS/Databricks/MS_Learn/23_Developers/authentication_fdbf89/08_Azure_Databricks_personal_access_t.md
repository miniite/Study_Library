---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_fdbf89/08_Azure_Databricks_personal_access_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks ODBC Driver - Azure Databricks personal access token (legacy)

[← Azure managed identities authentication](<07_Azure_managed_identities_authentic.md>) · [overview ↑](<_index.md>) · section 8/8 of [Authentication settings for the Databricks ODBC Driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to configure Azure Databricks authentication settings for the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a Azure Databricks personal access token, follow the steps in [Create personal access tokens for workspace users](<../pat/_index.md>).

To authenticate using an Azure Databricks personal access token, add the following configurations to your [compute settings](<../compute.md>) and any special or advanced [driver capability settings](<../capability.md>):

| Setting | Value |
| --- | --- |
| `AuthMech` | 3 |
| `UID` | `token` |
| `PWD` | The Databricks personal access token for your workspace user |

To create a DSN for non-Windows systems, use the following format:

```ini
[Databricks]
Driver=<path-to-driver>
Host=<server-hostname>
Port=443
HTTPPath=<http-path>
SSL=1
ThriftTransport=2
AuthMech=3
UID=token
PWD=<personal-access-token>
```

To create a DSN-less connection string, use the following format. This example includes line breaks for readability. Don't include these line breaks in your connection string:

```
Driver=<path-to-driver>;
Host=<server-hostname>;
Port=443;
HTTPPath=<http-path>;
SSL=1;
ThriftTransport=2;
AuthMech=3;
UID=token;
PWD=<personal-access-token>
```

- To get the value for `<path-to-driver>`, see [Download and install the Databricks ODBC Driver](<../download.md>).
- To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks ODBC Driver](<../compute.md>).
- Optionally, add special or advanced [driver capability settings](<../capability.md>).
