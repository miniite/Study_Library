---
id: "TOOLS/Databricks/MS_Learn/11_Genie/volumes/02_How_a_Genie_Agent_analyzes_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze files in volumes with a Genie Agent - How a Genie Agent analyzes files

[← What you can ask a Genie Agent about your files](<01_What_you_can_ask_a_Genie_Agent_abo.md>) · [Requirements →](<03_Requirements.md>) · section 2/7 of [Analyze files in volumes with a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Attach Unity Catalog volumes to a Genie Agent so business users can ask questions across PDFs and slide decks. Content search indexes them automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a user asks a question that requires context from a volume, the Genie Agent retrieves the file content that is most relevant to the question and adds it to the agent's context. The agent then reasons over that content together with any structured data to generate an answer with citations. These citations can point to the specific page of the source file (Beta).

File analysis runs only in Agent mode, which uses multi-step reasoning to retrieve and analyze the relevant files. See [Agent mode](<../concepts/06_Agent_mode.md#agent-mode>).

The Genie Agent always uses the permissions of the user who asks the question. A user who does not have at least `READ VOLUME` permission on an attached volume receives an error. Users can ask questions across a specific volume, multiple volumes, and structured data in the same conversation.
