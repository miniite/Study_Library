---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/pages/04_Bulk_import_Pages"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pages - Bulk import Pages

[← Create a Page](<03_Create_a_Page.md>) · [Collaborate on a Page →](<05_Collaborate_on_a_Page.md>) · section 4/6 of [Pages](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Author and govern Pages that define business concepts in Unity Catalog, organized under domains for people and Genie to reference as authoritative context.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your organization already documents its terms somewhere else, you can create Pages from those documents instead of writing each one by hand. Genie Code reads the documents you attach, extracts the terms it finds, and returns a set of proposed Pages. You review and edit the proposed Pages before any of them are created.

1. To access Pages, click **Discover**, then click **Pages**.
2. Click **Create page** to open the Page editor.
3. If the Genie Code pane isn't already open, click ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) in the upper-right corner of the page to open it.
4. In the Genie Code pane, click **Bulk import pages**.

   ![How to access the Bulk import pages feature from Genie](<../../_media/page_bulk_import_entry_a258cd_7e4ca3.png>)
5. Follow the prompts. Tell Genie Code which domains you want to add Pages to, and what knowledge sources to use. To attach source material, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) in the chat box, then use any of the following:

   - **Attach files**: Files from your local machine.
   - **Add context**: Unity Catalog and workspace objects.
   - **Connections**: External content accessible through MCP connections. You also manage your connections from here.

   You can also paste public links directly into the chat box.

   ![How to add external sources when bulk importing pages from Genie](<../../_media/pages_bulk_import_sources_1b974d_674c9d.png>)
6. Genie Code processes the sources and returns a deduplicated set of proposed Pages for review. You can resolve flags such as conflicts, duplicates, and low-confidence terms, edit the content, and exclude Pages you don't want.
7. When you finish reviewing, Genie Code creates all of the Pages at once as drafts. You can then review, edit, and publish them under their domains. See [Edit and publish Pages in draft](#publish-page).

## Edit and publish Pages in draft

Only the Page owner or a curator can edit or publish a draft.

1. Click **Discover**, then click **Pages**.
2. Click **State**, then click **Draft** to view all Pages currently in draft.

   ![See all draft Pages](<../../_media/page_find_drafts_709af9_863411.png>)
3. Click the Page you want to edit or publish.
4. Make edits to the Page by clicking **Edit**, or publish the Page by clicking **Publish**.

You can unpublish and republish a Page at any time. To unpublish a Page, click any published Page and click **Unpublish**.
