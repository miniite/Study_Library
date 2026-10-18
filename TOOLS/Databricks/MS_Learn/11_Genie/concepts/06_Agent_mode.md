---
id: "TOOLS/Databricks/MS_Learn/11_Genie/concepts/06_Agent_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents concepts - Agent mode

[← Improve response accuracy using Inspect](<05_Improve_response_accuracy_using_In.md>) · [Choose the right mode →](<07_Choose_the_right_mode.md>) · section 6/8 of [Genie Agents concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Genie Agents turn natural-language questions into SQL and return results governed by each user's own Unity Catalog permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent mode lets users get answers to complex, exploratory questions in a Genie Agent using multi-step reasoning and hypothesis testing. When you ask a question, Agent mode creates and refines a research plan, runs multiple SQL queries, learns from each result, and iterates until it has enough evidence to deliver a comprehensive report with citations, visualizations, and supporting tables.

Note

Agent mode was formerly known as Research Agent. This section covers Genie Agents Agent mode. For the developer-focused assistant that automates code, pipelines, and dashboards, see [Genie Code](<../genie_code.md>).



Unlike standard Genie queries, Agent mode:

- **Creates research plans**: Develops a structured approach and hypotheses for answering complex questions.
- **Runs multiple queries**: Executes several SQL queries to gather evidence from different angles.
- **Learns and iterates**: Continuously adjusts its approach based on what it discovers, refining its reasoning until it's confident in the answer.
- **Delivers comprehensive reports**: Provides detailed summaries with citations, visualizations, and supporting tables.

Agent mode can also use sources that an author attaches to the agent, including unstructured files in Unity Catalog volumes and external tools and sources connected through Databricks-provided MCP connectors. See [Analyze files in volumes with a Genie Agent](<../volumes/_index.md>) and [Connect a Genie Agent to external tools and sources](<../external_tools.md>).

You can run Agent mode programmatically through the Agent mode APIs. See the [Agent mode API reference](https://docs.databricks.com/api/genie/v1/agent-mode-create-response).

For Agent mode availability in your region, see [Databricks Designated Services](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services).

### Flash

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Genie Agents Flash Mode** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Flash is an Agent mode option that prioritizes response speed. It is most efficient on simpler tasks, such as breaking down a metric by region or counting open records.

Flash uses the same capabilities as standard Agent mode, including SQL queries, files in Unity Catalog volumes, uploaded files, and MCP connectors. To return answers faster, Flash spends less time reasoning, so its responses are more concise than standard Agent mode reports. For complex questions that need multi-step analysis, such as explaining why a metric changed, use standard Agent mode.

You choose Flash or standard Agent mode when you start a conversation, and the conversation keeps that option. To switch options, start a new conversation.

In US and EU workspaces, Flash is available in-Geo. In all other workspaces, Flash is available only if cross-Geo processing is enabled. See [Enable cross-Geo processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing).
