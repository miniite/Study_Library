---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/discover_page/02_Steps_for_consumers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/discover-page"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Discover page - Steps for consumers

[← Personas](<01_Personas.md>) · [Account-scoped Discover →](<03_Account_scoped_Discover.md>) · section 2/4 of [Discover page](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use the **Discover** page to browse curated data assets organized by domains and subdomains, and discover tables, dashboards, and Genie Agents in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/discover-page](https://learn.microsoft.com/en-us/azure/databricks/discover/discover-page); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Browse by domain

Click a card under **Browse by domain**.

![Browse by domain page with domain cards](<../../_media/domain_cards_3e9798_553c89.png>)

You can now see the assets in the domain.

![View assets in the "Sales Data" domain](<../../_media/sales_data_domain_assets_f5c16f_2d7057.png>)

### Genie-recommended domains

Domains group related data and AI assets around a business area or use case. The **Discover** page generates Genie-recommended domains from patterns across your organization's assets. These domains require a [curator](<../../27_Unity_Catalog/data_discovery.md#personas>) to review a Genie-recommended domain and publish it to make it available to everyone. To create and publish domains, see [Domains and subdomains](<../../27_Unity_Catalog/domains/_index.md>).

### Browse by subdomain

If a domain has subdomains, a **Subdomains** section appears on the domain page. Click a subdomain card to filter the domain's assets down to that subdomain. Assets in a subdomain also appear on the parent domain page. Subdomains narrow the view; they do not hide assets from the parent.

![Subdomains section on a domain page](<../../_media/subdomains_section_on_domain_page_1577ba_4ab343.png>)

In global search, the **Domain** filter includes both domains and subdomains, so you can scope results to a specific subdomain the same way you scope to a domain. When search results include an asset that belongs to a subdomain, the asset's domain and subdomain membership is shown on the result.

### Browse by asset type

On the **Discover** page, scroll down to view different sections by asset type, such as **Dashboards** and **Tables**.

Click **View all** under any asset type to browse all assets of that type, including **Certified assets** and **Assets suggested by AI**.

### Browse and search Pages

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the account console **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

If your organization uses [Pages](<../../27_Unity_Catalog/pages/_index.md>), Pages that define business concepts appear in a **Pages** section on the **Discover** page and on each domain page.

![Where to access Pages from the Discover page](<../../_media/page_entry_point_fcbfff_482253.png>)

From here, you filter results to a particular domain or subdomain, or use the search bar to look for a specific Page. Click into any Page to read its definition, structured fields, and any related assets or sources. Anyone with access to the parent domain can comment on or suggest edits to a published Page.

To learn how to author Pages and how Genie One uses them, see [Pages](<../../27_Unity_Catalog/pages/_index.md>).
