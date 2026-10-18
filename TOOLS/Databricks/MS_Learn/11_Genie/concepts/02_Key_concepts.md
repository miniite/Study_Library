---
id: "TOOLS/Databricks/MS_Learn/11_Genie/concepts/02_Key_concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents concepts - Key concepts

[← Example use case](<01_Example_use_case.md>) · [What data can I use? →](<03_What_data_can_I_use.md>) · section 2/8 of [Genie Agents concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Genie Agents turn natural-language questions into SQL and return results governed by each user's own Unity Catalog permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Concept | Description |
| --- | --- |
| Knowledge store | A collection of curated semantic definitions that enhances Genie's understanding of your data. The knowledge store includes agent-level table and column descriptions, synonyms, join relationships, SQL expressions, and prompt matching settings. Knowledge store configurations are scoped to the agent and do not affect Unity Catalog metadata. See [Build a knowledge store](<../tune_quality/02_Build_a_knowledge_store.md#build-a-knowledge-store>). |
| Instructions | Plain-text notes that tell Genie how to interpret your data and respond to questions. Instructions can describe business rules, preferred terminology, date formats, and other domain-specific context. See  [Provide instructions](<../tune_quality/01_Add_SQL_examples_and_instructions.md#provide-instructions>). |
| Example SQL queries | SQL queries that serve as reference answers for common questions. Genie intelligently selects relevant examples from the agent's query library to generate more accurate responses. See  [Add example SQL queries and functions](<../tune_quality/_index.md>). |
| Trusted assets | Parameterized example queries and SQL functions whose exact logic has been verified by an agent author. When Genie uses a trusted asset to generate a response, the answer comes from this verified logic. See [Review a response](<../talk_to_genie/_index.md>). |
| Benchmarks | A set of test questions used to evaluate and measure Genie Agent response accuracy. Unlike instructions, benchmarks are for evaluation only. Genie does not use benchmark questions or SQL to improve its context. See [Benchmarks](<../monitor/05_Benchmarks.md#benchmarks>). |
| Agent mode | A multi-step reasoning mode that performs deeper analysis across your data. Agent mode breaks complex questions into sub-tasks, runs multiple SQL queries, and returns a structured report with findings and visualizations. Use standard Agent mode for in-depth analysis, or Flash (Beta), an Agent mode option, for fast answers to quick questions. See [Agent mode](#agent-mode). |
