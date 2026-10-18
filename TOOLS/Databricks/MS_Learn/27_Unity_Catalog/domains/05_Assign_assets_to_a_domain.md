---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/domains/05_Assign_assets_to_a_domain"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Domains and subdomains - Assign assets to a domain

[← Create a subdomain](<04_Create_a_subdomain.md>) · [Customize the **Discover** page, domain, and subdomain layouts →](<06_Customize_the_Discover_page_domain.md>) · section 5/8 of [Domains and subdomains](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Create and manage domains and subdomains to organize data assets by business purpose in the Discover page.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are multiple ways to add assets to a domain:

- Add them directly from the domain page.
- Apply the corresponding governed tag to the assets.

### From the domain page

1. Go to the **Discover** page and click the domain you want to add assets to.
2. Click **Add to Domain** on the top right. You must have the permission to add the associated tag to the asset you are attempting to add to the domain.
3. In the **Asset Selector** modal, select the asset you would like to add to the domain and click **Add**.
   - The **Asset Selector** allows you to browse and search for assets across your workspace and catalog.
   - Depending on the type of assets you want to add, you can switch between **Workspace** (for assets like dashboards and Genie Agents) and **Catalog** (for assets like tables and metric views).
   - You can add one asset to a domain at a time.
4. If successfully added, the asset is displayed in the **Recently Added** section.

### By tagging assets

To assign an asset (for example, a catalog, schema, table, or dashboard) to a domain, you can also tag it with the governed tag that matches the domain. You can apply tags to tables, dashboards, and Genie Agents. See [Apply tags to Unity Catalog securable objects](<../../06_Data_guides/tags/_index.md>).

When you tag a catalog or schema with a domain's governed tag, the tables and other data assets it contains inherit that tag and appear in the domain, so you don't have to tag each asset individually.

An inherited domain tag can't be removed from an individual asset. To change it, update the tag on the parent catalog or schema.

### Assign assets to a subdomain

Assigning assets to a subdomain works the same way as assigning to a domain, but uses the subdomain's tag.

- **From the subdomain page**: Open the subdomain page and click **Add to Domain**. You must have permission to apply the subdomain tag to the asset.
- **By tagging assets**: Apply the subdomain's governed tag (for example, `Finance/Tax`) to the asset.

Because the parent domain tag and the subdomain tag are independent tags, tagging an asset with `Finance/Tax` does not automatically tag it with `Finance`. However, assets in a subdomain still appear in the parent domain's browse and search results.
