---
id: "TOOLS/Databricks/MS_Learn/11_Genie/volumes/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze files in volumes with a Genie Agent - Limitations

[← Content search supported regions](<05_Content_search_supported_regions.md>) · [Frequently asked questions →](<07_Frequently_asked_questions.md>) · section 6/7 of [Analyze files in volumes with a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Attach Unity Catalog volumes to a Genie Agent so business users can ask questions across PDFs and slide decks. Content search indexes them automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations apply:

- You can attach a maximum of 10 volumes to a Genie Agent.
- To use content from external sources such as Google Drive or SharePoint, attach MCP connectors instead. See [Connect a Genie Agent to external tools and sources](<../external_tools.md>).
- Every user of the agent must have both the **Workspace access** and **Databricks SQL access** entitlements. See  [Access entitlements](<../../26_Security_compliance/entitlements.md#access-entitlements>).
- During the Beta, account-only users can't use this feature. See [Account-only user access to Genie One](<../account_only_user_access.md>).

- Only Unity Catalog managed volumes support content search. External volumes and My Files volumes aren't supported. See [Store files in My Files](https://learn.microsoft.com/en-us/azure/databricks/volumes/my-files).
- Each workspace can have up to 250 volumes attached to Genie Agents.
- Each indexed volume can contain up to 10,000 files.
- Content search skips files larger than 100 MB and files with more than 500 pages.
- Content search supports PDF, JPG, JPEG, PNG, TIFF, TIF, DOC, DOCX, PPT, PPTX, MD, or TXT files. It skips all other file types.
