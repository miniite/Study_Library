---
id: "TOOLS/Databricks/MS_Learn/11_Genie/volumes/03_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze files in volumes with a Genie Agent - Requirements

[← How a Genie Agent analyzes files](<02_How_a_Genie_Agent_analyzes_files.md>) · [Attach volumes to a Genie Agent →](<04_Attach_volumes_to_a_Genie_Agent.md>) · section 3/7 of [Analyze files in volumes with a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Attach Unity Catalog volumes to a Genie Agent so business users can ask questions across PDFs and slide decks. Content search indexes them automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following requirements apply to the agent and its users:

- [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) enabled in your workspace.
- Agent mode available in your region. See [Databricks Designated Services](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services).
- A well-prepared Genie Agent with clear instructions and table metadata. See [Curate an effective Genie Agent](<../best_practices.md>).
- One or more Unity Catalog volumes that contain relevant files.
- At least `READ VOLUME` permission on the attached volumes for every user of the agent.
- [Lakebase](<../../08_Lakebase_Postgres/projects.md>), [`ai_parse_document`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document), and [Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md>) available in your region. See [Content search supported regions](#supported-regions).
