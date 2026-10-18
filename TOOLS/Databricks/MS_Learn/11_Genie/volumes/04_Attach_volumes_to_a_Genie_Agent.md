---
id: "TOOLS/Databricks/MS_Learn/11_Genie/volumes/04_Attach_volumes_to_a_Genie_Agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze files in volumes with a Genie Agent - Attach volumes to a Genie Agent

[← Requirements](<03_Requirements.md>) · [Content search supported regions →](<05_Content_search_supported_regions.md>) · section 4/7 of [Analyze files in volumes with a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Attach Unity Catalog volumes to a Genie Agent so business users can ask questions across PDFs and slide decks. Content search indexes them automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin, review the [Requirements](#requirements).

To attach volumes to a Genie Agent:

1. Open the Genie Agent that you want to add files to.
2. Open the **Sources** tab, then click **Add**.
3. Select one or more volumes. The Genie Agent processes the entire volume. You cannot attach a subset of the folders or files in a volume.
4. Add a clear description in the **Description** field. See [Optimize your agent for file questions](#optimize).

You can attach a volume as a source even when its catalog isn't accessible from this workspace by default, such as a catalog that is [bound to specific workspaces](<../../27_Unity_Catalog/workspace_catalog_binding.md>).

When you attach a volume, Azure Databricks automatically enables content search.

### How content search works

Content search parses and indexes your files so the Genie Agent can reason over a larger set of files, draw on specific passages across many files, and answer questions with lower latency. For file and volume limits, see [Limitations](#limitations).

Content search stays in sync with your volume automatically. When you add, change, or remove files, Azure Databricks updates the index to reflect your changes, so the Genie Agent reasons over current content without any manual step.

## Optimize your agent for file questions

After you attach your volumes, follow these recommendations to help the Genie Agent use their content:

- **Add a clear description**: Describe what content the volume contains, how it is organized, and how the agent should use it. The agent uses this description to retrieve relevant files.
- **Avoid duplicate content**: Attaching multiple volumes that contain overlapping information makes it harder for the agent to retrieve relevant documents. The same applies to individual files within a volume.
- **Avoid irrelevant files**: Include only files that are relevant to the agent's domain. Irrelevant files can confuse the agent.
- **Use clear file names**: Use descriptive file names so the agent can distinguish between files.

## Ask questions about files

To ask questions about files in a Genie Agent:

1. Open a Genie Agent that has volumes attached.
2. Turn on Agent mode in the chat box. You must use Agent mode to answer questions about files.
3. Enter a question and send your prompt. Agent mode retrieves context from the relevant volume, and then generates an answer after the analysis is complete.
