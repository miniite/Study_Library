---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/admin/02_Connect_data_managed_by_Unity_Cata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage connections in Partner Connect - Connect data managed by Unity Catalog to partner solutions

[← Manage partner account users](<01_Manage_partner_account_users.md>) · [Manage service principals and personal access tokens →](<03_Manage_service_principals_and_pers.md>) · section 2/4 of [Manage connections in Partner Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Administer Databricks Partner Connect: manage service principals, personal access tokens, and partner account users, and disconnect a workspace from a partner.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your workspace is Unity Catalog-enabled, you can connect select partner solutions to data managed by Unity Catalog. When you create the connection using Partner Connect, you can choose whether the partner uses the legacy Hive metastore (`hive_metastore`) or another catalog that you own. Metastore admins can select any catalog in the metastore that's assigned to your workspace.

Note

If a partner solution doesn't support Unity Catalog with Partner Connect, you can only use the workspace default catalog. If the default catalog isn't `hive_metastore` and you don't own the default catalog, you'll receive an error.

For a list of partners that support Unity Catalog with Partner Connect, see the [Azure Databricks Partner Connect partners](<../integrations.md#partner-connect>) list.

For information about troubleshooting connections, see [Troubleshoot Partner Connect](<../troubleshoot.md>).
