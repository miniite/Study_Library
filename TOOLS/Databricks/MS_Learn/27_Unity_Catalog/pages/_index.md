---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/pages"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pages

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages)

<!-- explainer:start -->
> **From Microsoft Learn** - Author and govern Pages that define business concepts in Unity Catalog, organized under domains for people and Genie to reference as authoritative context.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the account console **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

A *Page* is a governed, authoritative definition of a business concept, such as a critical term, entity, or acronym. Pages are built into the [Discover page](<../../06_Data_guides/discover_page/_index.md>) and organized by [domain and subdomain](<../domains/_index.md>). Each domain and subdomain has its own set of Pages, and users with access to a domain can create and govern them.

Pages are part of [Unity Catalog semantics](<../uc_semantics.md>): the business context that you define and govern explicitly, forming the human-modeled layer of the [Genie Ontology](<../../11_Genie/chat/_index.md>). When Genie One answers a question about a concept you've defined in a Page, it prioritizes the Page's definition over context it infers automatically, and cites the Page so users can confirm the source. See [How Genie One uses Pages](#genie).

## Sections (read in order)

1. [What's in a Page](<01_What_s_in_a_Page.md>)
2. [Permissions](<02_Permissions.md>)
3. [Create a Page](<03_Create_a_Page.md>)
4. [Bulk import Pages](<04_Bulk_import_Pages.md>)
5. [Collaborate on a Page](<05_Collaborate_on_a_Page.md>)
6. [How Genie One uses Pages](<06_How_Genie_One_uses_Pages.md>)
