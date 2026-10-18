---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/admin/01_Manage_partner_account_users"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage connections in Partner Connect - Manage partner account users

[← overview](<_index.md>) · [Connect data managed by Unity Catalog to partner solutions →](<02_Connect_data_managed_by_Unity_Cata.md>) · section 1/4 of [Manage connections in Partner Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Administer Databricks Partner Connect: manage service principals, personal access tokens, and partner account users, and disconnect a workspace from a partner.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin](https://learn.microsoft.com/en-us/azure/databricks/partner-connect/admin); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For partners that allow users to use Partner Connect to sign in to that partner's account or website (such as Fivetran and Rivery), when someone in your organization connects from one of your Azure Databricks workspaces to a partner for the first time, that person becomes the *partner account administrator* for that partner across all of your organization's workspaces. To enable other users within your organization to sign in to that partner, your partner account administrator must first add those users to your organization's partner account. Some partners allow the partner account administrator to delegate this permission as well. For details, see the documentation on the partner's website.

If no one can add users to your organization's partner account (for example, your partner account administrator is no longer available), contact the partner for assistance. For support links, see the list of [Azure Databricks Partner Connect partners](<../integrations.md#partner-connect>).
