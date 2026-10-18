---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_fdbf89/07_Azure_managed_identities_authentic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks ODBC Driver - Azure managed identities authentication

[← Microsoft Entra ID OAuth machine-to-machine (M2M) authentication](<06_Microsoft_Entra_ID_OAuth_machine_t.md>) · [Azure Databricks personal access token (legacy) →](<08_Azure_Databricks_personal_access_t.md>) · section 7/8 of [Authentication settings for the Databricks ODBC Driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to configure Azure Databricks authentication settings for the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

ODBC driver 2.7.7 and above supports Azure managed identities authentication. Use this authentication method when working with Azure resources that support managed identities, such as Azure VMs.

- For information about managed identities, see [What are managed identities for Azure resources?](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview).
- To learn how to create a managed identity and give it permission to access Azure Databricks workspaces, see [Use Azure managed identities with Azure Databricks](<../azure_mi_auth/_index.md>).

To authenticate using Azure managed identities authentication, add the following configurations to your [compute settings](<../compute.md>) and any special or advanced [driver capability settings](<../capability.md>):

| Setting | Value |
| --- | --- |
| `AuthMech` | 11 |
| `Auth_Flow` | 3 |
| `Auth_Client_ID` | The Azure managed identity's ID. |
| `Azure_workspace_resource_id` | The Azure resource ID for your Azure Databricks workspace. To get this ID, in your Azure Databricks workspace's top navigation bar, click your username and then click **Azure Portal**. On the Azure Databricks workspace resource page that appears, click **Properties** under **Settings** in the sidebar. The ID is in **Id** under **Essentials**. |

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
Auth_Flow=3
Auth_Client_ID=<azure-managed-identity-ID>
Azure_workspace_resource_id=<azure-workspace-resource-ID>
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
Auth_Flow=3;
Auth_Client_ID=<azure-managed-identity-ID>;
Azure_workspace_resource_id=<azure-workspace-resource-ID>
```

- To get the value for `<path-to-driver>`, see [Download and install the Databricks ODBC Driver](<../download.md>).
- To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks ODBC Driver](<../compute.md>).
- Optionally, add special or advanced [driver capability settings](<../capability.md>).
