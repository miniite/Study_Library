---
id: "TOOLS/Databricks/MS_Learn/11_Genie/volumes/07_Frequently_asked_questions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze files in volumes with a Genie Agent - Frequently asked questions

[← Limitations](<06_Limitations.md>) · [overview ↑](<_index.md>) · section 7/7 of [Analyze files in volumes with a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Attach Unity Catalog volumes to a Genie Agent so business users can ask questions across PDFs and slide decks. Content search indexes them automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following questions cover common topics for analyzing files in volumes.

### How is this feature billed?

Azure Databricks charges for the following:

- **Preparing files**: When Azure Databricks enables content search or syncs a volume, it parses your files with the `ai_parse_document` AI function, which is billed under [AI Functions pricing](https://www.databricks.com/product/pricing/ai-functions).
- **Answering questions**: The agent's reasoning over your files is billed as part of standard Genie usage. See [Genie pricing](https://www.databricks.com/product/pricing/genie).

### Can I analyze files in volumes through the API?

Yes. You can analyze files in volumes through the Agent mode APIs. See the [Agent mode API reference](https://docs.databricks.com/api/genie/v1/agent-mode-create-response).

## Additional resources

See the following resources for related information:

- [Genie Agents concepts](<../concepts/_index.md>)
- [Create and manage a Genie Agent](<../set_up/_index.md>)
- [Curate an effective Genie Agent](<../best_practices.md>)
- [Upload a file to a Genie Agent](<../file_upload.md>)
