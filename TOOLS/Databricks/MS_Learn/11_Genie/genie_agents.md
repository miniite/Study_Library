---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie_agents"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/)

<!-- explainer:start -->
> **From Microsoft Learn** - Genie Agents are domain-specific natural-language interfaces in Azure Databricks that turn business users' plain-English questions into SQL, tables, and charts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Genie Agent is a domain-specific natural-language chat interface in Azure Databricks where users ask questions of their data and get back SQL queries, results tables, and visualizations. Data analysts curate each agent with datasets registered to Unity Catalog, example SQL queries, SQL expressions for business semantics, and text instructions tailored to the organization's terminology.

Note

Genie Agents were formerly known as Genie Spaces.

Genie Agents are part of the Genie family of AI experiences. Business users who want a single chat interface across data assets, dashboards, and apps should use [Genie One](<genie_one/_index.md>). Developers and technical practitioners who want an AI assistant for writing code, generating pipelines, and building dashboards should use [Genie Code](<genie_code.md>). For privacy, trust, and security details, see [Databricks AI assistive features trust and safety](<databricks_ai_trust/_index.md>).

## Get started

| Topic | Description |
| --- | --- |
| [Genie Agents concepts](<concepts/_index.md>) | Learn what Genie Agents are, how they generate responses, and how data access works. |
| [Create and manage a Genie Agent](<set_up/_index.md>) | Create a Genie Agent and configure datasets, SQL queries, and instructions. |

## For agent authors

| Topic | Description |
| --- | --- |
| [Tune Genie Agent quality](<tune_quality/_index.md>) | Add metrics, business rules, and verified answers to improve response quality. |
| [Test and monitor a Genie Agent](<monitor/_index.md>) | Test your agent, run benchmarks, and review Genie's performance. |
| [Embed a Genie Agent in an external app](<embed.md>) | Embed a Genie Agent in an external application. |
| [Curate an effective Genie Agent](<best_practices.md>) | Follow recommended patterns for data selection, instructions, and managing agents. |
| [Analyze files in volumes with a Genie Agent](<volumes/_index.md>) | Attach Unity Catalog Volumes so users can ask questions about unstructured files alongside structured data. |
| [Connect a Genie Agent to external tools and sources](<external_tools.md>) | Attach MCP connectors so the agent can use external tools and sources such as Google Drive and Slack. (Beta) |
| [Troubleshoot Genie Agents](<troubleshooting/_index.md>) | Diagnose and resolve common issues with your agent. |

## For agent consumers

| Topic | Description |
| --- | --- |
| [Use a Genie Agent to explore business data](<talk_to_genie/_index.md>) | Ask data questions in natural language and explore results. |
| [Upload a file to a Genie Agent](<file_upload.md>) | Blend local CSV and Excel files with Unity Catalog data to answer questions. |

## Advanced topics

| Topic | Description |
| --- | --- |
| [Use the Genie Agents API](<conversation_api/_index.md>) | Integrate Genie into applications and chatbots using the Conversation API. |
