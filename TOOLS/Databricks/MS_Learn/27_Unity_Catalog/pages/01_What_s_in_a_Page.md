---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/pages/01_What_s_in_a_Page"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pages - What's in a Page

[← overview](<_index.md>) · [Permissions →](<02_Permissions.md>) · section 1/6 of [Pages](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Author and govern Pages that define business concepts in Unity Catalog, organized under domains for people and Genie to reference as authoritative context.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Page contains the following fields:

| Field | Description |
| --- | --- |
| Domain | The domain or subdomain the Page belongs to. |
| Owner | The user responsible for the Page. The creator is the owner by default. |
| Synonyms | Alternative names for the concept. |
| Description | A short summary of the concept. |
| Page body | Freeform, rich-text content that supports links, images, tables, and inline `@` tagging of Unity Catalog and workspace assets. |
| Related assets | A list of Azure Databricks assets (workspace and Unity Catalog objects) that logically connect to, depend on, or contextualize the Page, such as parent and child Pages, dependent metrics, or associated tables. |
| Sources | A list of Azure Databricks and external assets (workspace and Unity Catalog objects, links) that serve as the origin of the Page content. |

An asset can appear under both **Related assets** and **Sources** on the same Page.

Example: an **Estimates** Page

The following example defines an **Estimates** term in the **Financial Data** domain. It leads with a precise definition of the concept, explains how the business uses it, and lists examples of its usage.

![A Page defining the term "Estimates" in a Financial Data domain, with structured fields followed by Definition, Business use, and Examples sections](<../../_media/pages_example_page_f8b38d_914f96.png>)
