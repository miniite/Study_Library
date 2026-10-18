---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/tableau/02_General_requirements_to_connect_Ta"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Tableau and Azure Databricks - General requirements to connect Tableau and Azure Databricks

[← Explore in Tableau Cloud from Azure Databricks](<01_Explore_in_Tableau_Cloud_from_Azur.md>) · [Connect Azure Databricks to Tableau Desktop using Partner Connect →](<03_Connect_Azure_Databricks_to_Tablea.md>) · section 2/6 of [Connect Tableau and Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use Partner Connect to connect from Azure Databricks to Tableau Desktop and how to connect from Tableau Desktop or Tableau Cloud to Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/tableau); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

For Tableau Desktop, you can use the [Databricks OSS ODBC Driver](<../../23_Developers/odbc_oss.md>), which is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types), instead of Databricks ODBC Driver 2.x. It supports SQL warehouses, including [Lakehouse//RT](<../../18_Compute/real_time/_index.md>), but not all-purpose compute.

### Connection information

The connection details for a compute resource or SQL warehouse, specifically the **Server Hostname** and **HTTP Path** values.

- [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).

### Connect data managed by Azure Databricks Unity Catalog to Tableau Desktop

- [Tableau Desktop](https://www.tableau.com/products/desktop) 2019.3 or above.
- [Databricks ODBC Driver](https://databricks.com/spark/odbc-drivers-download) 2.6.15 or above.

### Authentication options

Use one of the following authentication options:

- (Recommended) A [Microsoft Entra ID (formerly Azure Active Directory) token](<../../23_Developers/auth.md>) or your Microsoft Entra ID account credentials.
- A Azure Databricks [personal access token](<../../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../../25_Administration/manage_service_principals/_index.md>).
- A [service principal](<../../25_Administration/service_principals.md>) to use **Service Principal OAuth** for machine-to-machine (M2M) authentication that uses the OAuth client credentials flow. The following are required:

  - A supported Tableau product:
    - Cloud or Desktop 2025.2 or above
    - Server or Bridge 2025.3 or above
  - [Databricks ODBC driver](https://databricks.com/spark/odbc-drivers-download) 2.8.2 or above

  Note

  Only Azure Databricks service principals are supported. Microsoft Entra ID service principals are not supported.

Tableau Desktop and Tableau Cloud use single-use refresh tokens by default for enhanced security. To turn off this feature, see [Single-use refresh tokens](<../single_use_tokens.md>).

### Required Microsoft Entra ID roles

You must be assigned one of the following Microsoft Entra ID roles:

- [Application Administrator](https://learn.microsoft.com/en-us/azure/active-directory/roles/permissions-reference#application-administrator)
- [Cloud Application Administrator](https://learn.microsoft.com/en-us/azure/active-directory/roles/permissions-reference#cloud-application-administrator)

If the [admin consent workflow](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/configure-admin-consent-workflow) is configured, non-admins can request access to Tableau at sign in.
