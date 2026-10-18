---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/pages/06_How_Genie_One_uses_Pages"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pages - How Genie One uses Pages

[← Collaborate on a Page](<05_Collaborate_on_a_Page.md>) · [overview ↑](<_index.md>) · section 6/6 of [Pages](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Author and govern Pages that define business concepts in Unity Catalog, organized under domains for people and Genie to reference as authoritative context.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create Pages, Genie One retrieves them and uses the context you defined when it answers questions.

![User asking a question in Genie One, which uses Genie Ontology results in its thought process](<../../_media/genie_one_pages_1_question_61dd23_2211fb.png>)

When a user asks Genie One a question involving a business term or concept you've defined in a Page, Genie One checks the [Genie Ontology](<../../11_Genie/chat/_index.md>) for matching context. It prioritizes usage of the human-modeled context in your Pages over context it infers automatically to generate answers to your questions. Genie One then answers using the Page's definition and surfaces the Page as a citation in its response. Users can click the citation to open the full Page and verify the information.

![Sample answer from Genie One citing a Page](<../../_media/genie_one_pages_2_answer_1dc7a1_8ee0f9.png>)

Which Pages Genie One can retrieve depends on their state:

- **Published Pages** are available in all Genie One conversations.
- **Draft Pages** are only available in Genie One conversations with the Page owner.

## Track Page audit events

Admins can use the audit log system table (`system.access.audit`) to monitor activity on Pages, such as when users create, update, delete, or view Pages and when they link assets to Pages. Pages events are logged at the account level under the `pages` service. For the full list of events and their request parameters, see [Pages events](<../../25_Administration/audit_logs_05dc40/_index.md>).
