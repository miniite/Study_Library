---
id: "TOOLS/Databricks/MS_Learn/11_Genie/databricks_ai_trust/01_Data_sent_to_the_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI assistive features trust and safety - Data sent to the models

[← overview](<_index.md>) · [Storage and access →](<02_Storage_and_access.md>) · section 1/5 of [Databricks AI assistive features trust and safety](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - How Databricks protects data you submit to AI assistive features such as Genie Code, Genie Agents, and Genie One.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### What services and models do partner-powered AI assistive features use?

If the **partner-powered AI features** setting is enabled, Databricks AI assistive features use models hosted by Azure OpenAI service or Anthropic on Databricks.

Some features, such as Genie Code Autocomplete, use a Databricks-hosted model even when the setting is enabled. If you disable the **partner-powered AI features** setting, some AI assistive features may use a Databricks-hosted model. For more information, see [Partner-powered AI features](<../partner_powered.md>).

### What data is sent to the models?

Databricks sends only the data needed to provide the service. In general, this includes your prompt (for example, your question, code, or query) and relevant metadata such as table and column names and descriptions, sample values, errors, and previous questions. The exact data differs by feature:

- **Genie Code** sends code and queries in the current notebook cell or SQL editor tab, table and column names and descriptions, previous questions, and favorite tables. When [partner-powered AI features](<../partner_powered.md>) are enabled, Genie Code works as an agent and can also analyze cell outputs and read data samples from tables, similar to other coding agents in the industry.
- **Genie Agents** use the natural language prompt, table names and descriptions, relevant values, general instructions, example SQL queries, and SQL functions.
- **[Genie One](<../genie_one/_index.md>)** sends your natural language question and relevant metadata, such as table and column names, descriptions, and sample values, when you chat with your data. Genie One answers by routing to your Genie Agents and searching data assets that you have permission to access. When you connect [external sources](<../external_sources.md>), such as Google Drive, Microsoft 365, or Slack, Genie One can also send content from those sources to answer your question.
- **[Genie Ontology](<../chat/_index.md>)** is the unified context layer that gives Genie a business-aware map of your organization, bringing together modeled context (Unity Catalog semantics, such as metric views and domains) and inferred context that Genie automatically builds and maintains from your existing assets and usage. Extracted ontology snippets respect the permissions of the source assets. To generate the inferred context, Genie extracts knowledge from sources including metric views, dashboards, SQL queries, and Genie Agents.
- **AI-generated comments** send metadata for the object being documented and its parent objects, including catalog, schema, table, function, model, and volume names, their current comments, and column details (name, type, whether it's a primary key, and current column comment).

### Does the data sent to the models respect the user's Unity Catalog permissions?

Yes, all data sent to AI assistive feature models respect Unity Catalog permissions, so no data users do not have access to is sent to such models.

### Do partner model providers store my data?

No. When using partner models through Databricks, partner model providers do not store prompts or responses.
