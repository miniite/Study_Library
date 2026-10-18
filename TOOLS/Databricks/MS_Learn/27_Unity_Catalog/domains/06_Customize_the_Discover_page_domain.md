---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/domains/06_Customize_the_Discover_page_domain"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Domains and subdomains - Customize the **Discover** page, domain, and subdomain layouts

[← Assign assets to a domain](<05_Assign_assets_to_a_domain.md>) · [Manage domains with the REST API →](<07_Manage_domains_with_the_REST_API.md>) · section 6/8 of [Domains and subdomains](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Create and manage domains and subdomains to organize data assets by business purpose in the Discover page.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Custom section data is replicated globally. Do not use titles, subtitles, or other metadata that could compromise the security of your resources. For example, do not use titles or subtitles that contain personal or sensitive information.

1. Click **Edit Sections** at the top-right of the **Discover** page, any domain page, or any subdomain page. This takes you to a draft state of the page where you can customize existing sections, create custom sections, delete custom sections, hide default sections, and reorder sections on the page.
2. To create a new section, click the **+ Section** divider.
3. In the **Create section** modal, add a **Title** and a **Subtitle**, then select how to define the section's assets:

   - **Search query**: The section auto-fills with assets matching the search query you define. Results are ranked automatically based on relevance and usage signals; you can pin specific assets to elevate them to the top. See [Pin or reorder assets in a section](#manual-pinning).
   - **Manually selected**: Select a fixed set of assets and order them yourself. See [Pin or reorder assets in a section](#manual-pinning).

   Users browsing the domain or **Discover** page must have either the `BROWSE` or `VIEW` permission to see the items in the section.

![Create section modal](<../../_media/discover_page_create_section_c4de02_6c7d1d.png>)

1. Click **Save**, then click **Publish** to update the current **Discover** page, domain, or subdomain layout for your organization.

For a subdomain card to appear on its parent domain page, the parent must also be republished — open the parent domain, click **Edit Sections**, then **Publish**.

### Pin or reorder assets in a section

How asset order works in a section depends on the section type. In a manually-selected section, you reorder the assets you've chosen. In a search-query section, you pin specific assets to elevate them above the auto-ranked results.

**Reorder assets in a manually-selected section**

In a manually-selected section, you select every asset that appears and define the order yourself.

1. Open the manually-selected section in edit mode, or create one.
2. In the section's edit modal, use the up and down chevrons next to each selected asset to define the order they appear in.

   ![Up and down chevrons next to selected assets in a manually-selected section](<../../_media/manually_selected_chevrons_930df9_405d20.png>)
3. Click **Save** (or **Save as draft**), then **Publish** to make the section visible to consumers.

**Pin assets in a search-query section**

In a search-query section, assets are auto-selected by your query and ranked automatically. You can pin specific assets so they appear at the top, ahead of the auto-ranked results.

1. Open the search-query section in edit mode, or create one.
2. In the section's edit modal, you see all the assets matching the search query. On the asset card you want to pin, click the pin button in the bottom-right corner. The asset moves to the top of the section's results.

   ![Pin button on an asset card in a search-query section](<../../_media/section_pin_button_8fbfc4_f11cc4.png>)
3. Click **Save**, then **Publish**.
