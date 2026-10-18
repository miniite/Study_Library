---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/pages/03_Create_a_Page"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pages - Create a Page

[← Permissions](<02_Permissions.md>) · [Bulk import Pages →](<04_Bulk_import_Pages.md>) · section 3/6 of [Pages](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Author and govern Pages that define business concepts in Unity Catalog, organized under domains for people and Genie to reference as authoritative context.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every Page is attached to a domain or subdomain, so you need at least one domain set up before you can create Pages. See [Create a domain](<../domains/_index.md>).

You can author a Page manually or generate one with Genie Code from source material.

Warning

Page data does not support customer-managed key (CMK) encryption and is stored in plain text that may be replicated globally. Do not use page names, descriptions, synonyms, and body text that can compromise the security of your resources. For example, do not include PII, regulated data, or other sensitive information in Page data.

1. To access Pages, click **Discover**, then click **Pages**.

   ![How to access Pages from the Discover page](<../../_media/page_entry_point_fcbfff_482253.png>)
2. Click **Create page** to open the Page editor.

   ![Create a new page](<../../_media/page_create_page_6b0ac9_4aba04.png>)
3. Confirm or select the **Domain**. The domain is filled in automatically if you opened the editor from within a domain, and left empty otherwise.
4. Add the Page content:

   - To author manually, fill in the structured fields and Page body.
   - To generate the Page with Genie Code, use the Genie Code pane in the Page editor. You can also open the pane from the **Discover** page or a specific domain page. Attach source material in the pane, which can include external content accessible through MCP connections, public links, files, and Unity Catalog and workspace assets. After Genie Code drafts the structured fields and Page body, attach the appropriate source material under **Sources** and **Related assets**.
5. Save your work as a draft anytime by clicking **Save as draft**. To publish the Page, click **Publish**.
