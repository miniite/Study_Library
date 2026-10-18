---
id: "TOOLS/Databricks/MS_Learn/11_Genie/databricks_ai"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI assistive features

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks AI assistive features are ready-to-use tools, including Genie Code, Genie Agents, and Genie One, governed by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks AI assistive features are built-in tools that help everyone in your organization work with data and AI. They support developers using Genie Code and business users asking questions in Genie One. These features respect the governance and controls established in Unity Catalog.

## What are Databricks AI assistive features?

Databricks AI assistive features are ready-to-use tools available in Databricks workspaces that provide intelligent support and assistance with various tasks.

Databricks AI assistive features comprise of:

| AI assistive feature | Description |
| --- | --- |
| [Genie Code](<genie_code.md>) | An AI assistant that helps users interact with their data, notebooks, and workflows by providing intelligent, context-aware responses and automation. |
| [Genie Agents](<genie_agents.md>) | Set up Genie Agents to explore chosen datasets through natural language. Ask Genie questions about your company’s data to analyze information and gain business insights. |
| [Genie One](<genie_one/_index.md>) | The simplified Azure Databricks interface for business users. Its chat experience answers business questions in natural language using your Genie Agents, dashboards, queries, and connected external sources, such as Google Drive and SharePoint. |
| [Genie Ontology](<chat/_index.md>) | A map of your data and business that Genie automatically generates and maintains to return more accurate, lower-latency responses. |
| [AI-generated comments](<../06_Data_guides/ai_comments.md>) | Auto-generated comments that describe your Unity Catalog objects, including tables, columns, catalogs, and schemas using metadata. |
| [Intelligent search](<../05_Workspace_UI/search/01_Intelligent_search.md#intelligent-search>) | AI-powered search experience that uses Unity Catalog comments to provide more context-aware search results. |

These features use compound AI systems that combine the use of AI models, retrieval, ranking, and personalization systems to understand your organization's data and usage patterns. They enable everyone in an organization to be more productive using data and AI, while maintaining the governance and controls established in Unity Catalog.

## Partner-powered AI features

By default, Databricks AI assistive features are partner-powered by Azure OpenAI service and Anthropic on Databricks.

Admins can choose to disable the **partner-powered AI features** setting. When the setting is disabled, Databricks AI assistive features use Databricks-hosted models where available, or are disabled entirely. For more information, see [Partner-powered AI features](<partner_powered.md>).

## Databricks-hosted models for AI-powered features

Databricks recommends using [Partner-powered AI features](<partner_powered.md>) for the best experience with AI assistive features. However, workspaces admins can set up their workspaces to use Genie Code fully powered by models hosted and served directly on Databricks infrastructure, at no additional cost.

Databricks-hosted models for Genie Code is the default experience for workspaces in the United States and EU data boundary that have disabled [Partner-powered AI features](<partner_powered.md>). For workspaces in other geographies to use Databricks-hosted models for AI-powered features, the workspace must have both **[Enforce data processing within workspace Geography for Designated Services](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing)** and **partner-powered AI features** settings **disabled**.

See [Databricks AI assistive features trust and safety](<databricks_ai_trust/_index.md>).

## Databricks AI features: Trust and safety

Databricks understands the importance of your data and the trust you place in us when you use Databricks services. Databricks is committed to the highest standards of data protection and has implemented rigorous measures to ensure your information is protected. For details, see [Databricks AI assistive features trust and safety](<databricks_ai_trust/_index.md>).
