---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_dd69d9/03_OAuth_machine_to_machine_M2M_authe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver - OAuth machine-to-machine (M2M) authentication

[← OAuth user-to-machine (U2M) authentication](<02_OAuth_user_to_machine_U2M_authenti.md>) · [Databricks personal access token →](<04_Databricks_personal_access_token.md>) · section 3/4 of [Authentication settings for the Databricks JDBC Driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to configure authentication settings such as OAuth and PAT for the Databricks JDBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The JDBC driver supports OAuth machine-to-machine (M2M) authentication using one of the following principals or identity. See [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>).

- A Databricks service principal
- An Azure managed service principal
- An Azure managed identity ([system-assigned or user-assigned](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview))

### M2M using Databricks managed service principal

To configure authentication using a Databricks managed service principal:

1. Create [a Databricks managed service-principal](<../../25_Administration/service_principals.md>) and assign it to Databricks accounts and workspaces.
2. Create a Databricks OAuth secret for the service principal. See [Manually generate OAuth M2M access tokens](<../oauth_m2m/_index.md>).
3. Grant access permissions to [clusters](<../../18_Compute/clusters_manage/_index.md>) and [SQL warehouses](<../../18_Compute/create/_index.md>).
4. Add the following properties to your existing JDBC connection URL or `java.util.Properties` object:

   - `AuthMech` set to `11` (OAuth 2.0 authentication)
   - `Auth_Flow` set to `1` (M2M client credentials mode)
   - `OAuth2ClientID` set to the service principal's **Application (client) ID** value
   - `OAuth2Secret` set to the service principal's Databricks OAuth secret

   See [Authentication properties](<../properties/_index.md>).

### M2M using Azure managed service principal

To configure authentication using an Azure managed service principal:

1. Create a Databricks OAuth secret for the service principal. See [Manually generate OAuth M2M access tokens](<../oauth_m2m/_index.md>).
2. Grant access permissions to [clusters](<../../18_Compute/clusters_manage/_index.md>) and [SQL warehouses](<../../18_Compute/create/_index.md>).
3. Add the following properties to your existing JDBC connection URL or `java.util.Properties` object:

   - `AuthMech` set to `11` (OAuth 2.0 authentication)
   - `Auth_Flow` set to `1` (M2M client credentials mode)
   - `OAuth2ClientID` set to the service principal's **Application (client) ID** value
   - `AzureTenantID` set to the [Azure tenant ID](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/%7E/Overview) found in Azure Active Directory
   - `OAuth2Secret` set to the service principal's Databricks OAuth secret

   See [Authentication properties](<../properties/_index.md>).

### M2M using Azure managed identities

To configure authentication using Azure managed identities:

1. Configure [managed identities for your Azure resources](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/how-manage-user-assigned-managed-identities).
2. Grant access permissions to [clusters](<../../18_Compute/clusters_manage/_index.md>) and [SQL warehouses](<../../18_Compute/create/_index.md>).
3. Add the following properties to your existing JDBC connection URL or `java.util.Properties` object:

   - `AuthMech` set to `11` (OAuth 2.0 authentication)
   - `Auth_Flow` set to `3` (managed identity mode)
   - `OAuth2ClientID` set to the **Client ID** of the managed identity. This is required only if you're using a user-assigned managed identity.
   - `Azure_workspace_resource_id` set to your Databricks workspace's Azure Resource ID

   See [Authentication properties](<../properties/_index.md>).
