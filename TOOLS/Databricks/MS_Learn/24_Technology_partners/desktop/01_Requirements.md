---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/desktop/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Power BI Desktop to Azure Databricks - Requirements

[← overview](<_index.md>) · [Connect to Azure Databricks using Partner Connect →](<02_Connect_to_Azure_Databricks_using.md>) · section 1/5 of [Connect Power BI Desktop to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Connect Microsoft Power BI Desktop to Azure Databricks clusters and SQL warehouses using Partner Connect, a manual connection, or the OpenSharing connector.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/desktop); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- To use data managed by Unity Catalog with Power BI, Databricks recommends using the latest version of Power BI Desktop.

Note

If your operating system is not Windows, run Power BI Desktop on a physical host or a Windows-based virtual machine and then connect to it from your operating system.

If you use a version of Power BI Desktop below 2.85.681.0, install the [Databricks ODBC driver](https://databricks.com/spark/odbc-drivers-download) in the same environment as Power BI Desktop.

- One of the following to authenticate:

  - An Azure Databricks [personal access token](https://docs.databricks.com/api/workspace/tokenmanagement) or your Microsoft Entra ID account credentials.

    Note

    As a security best practice when you authenticate with personal access tokens, Databricks recommends that you use personal access tokens belonging to [service principals](<../../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../../25_Administration/manage_service_principals/_index.md>).
  - An Azure Databricks service principal for M2M OAuth. Power BI Desktop 2.143.878.0 (May 2025 release) or above is required for this authentication method. See [Configure service principals on Azure Databricks for Power BI](<../m2m.md>).

    Important

    If you use an Microsoft Entra ID managed service principal, any workflow that runs longer than 1 hour fails.

  Note

  If you use OAuth application (U2M) for authentication, single‑use refresh tokens are used by default for enhanced security. To configure or disable this feature, see [Single-use refresh tokens](<../single_use_tokens.md>).

- A Databricks SQL [warehouse](<../../18_Compute/sql_warehouse.md>).
