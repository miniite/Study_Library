---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie/)

<!-- explainer:start -->
> **From Microsoft Learn** - Genie is the family of Azure Databricks AI experiences for working with data in natural language, including Genie One for business users, Genie Agents for domain-specific data environments, and Genie Code for developers. Every answer is grounded in your organization data and governed through Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/](https://learn.microsoft.com/en-us/azure/databricks/genie/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie is the Azure Databricks AI experience for users. It gives every user in your organization a single place to ask data questions in natural language, explore AI/BI dashboards, and run Azure Databricks Apps. Every answer is grounded in your organization's data and governed through Unity Catalog. The Genie products are part of [Databricks AI assistive features](<databricks_ai.md>), the built-in tools that help everyone in your organization work with data and AI.

The Genie family of AI experiences is built on the same governed data foundation:

- **Genie One:** A simplified interface for business users to discover and interact with data assets.
- **Genie Agents:** Domain-specific environments where data teams configure trusted data, metrics, and business rules that power Genie One answers.
- **Genie Code:** The AI coding and data assistant for developers and technical practitioners inside the Azure Databricks workspace.

## Genie One

| Topic | Description |
| --- | --- |
| [Use Genie One](<genie_one/_index.md>) | Navigate Genie One, browse assets, and interact with your data. |
| [Chat in Genie One](<chat/_index.md>) | Ask data questions in natural language and get answers grounded in your organization's data. |
| [Account-level Genie One](<genie_one/_index.md>) | Discover and interact with shared assets across all workspaces in your account from a single entry point. |

## Genie mobile

| Topic | Description |
| --- | --- |
| [Use Genie on mobile](<mobile.md>) | Access Genie One from iOS and Android devices to ask data questions, view dashboards, and run Databricks Apps. |

## Genie Code

| Topic | Description |
| --- | --- |
| [Genie Code](<genie_code.md>) | Learn about Genie Code capabilities across notebooks, pipelines, dashboards, and more. |
| [Use Genie Code](<features_capabilities.md>) | Chat with Genie Code, get inline suggestions, and run agentic tasks in your workspace. |
| [Add custom instructions](<instructions.md>) | Customize Genie Code behavior with workspace-level and personal instructions. |

## Genie Agents

| Topic | Description |
| --- | --- |
| [Genie Agents](<genie_agents.md>) | Learn how Genie Agents work and how to set one up. |
| [Create and manage a Genie Agent](<set_up/_index.md>) | Configure datasets, sample queries, and instructions to create a trusted data environment for business users. |
| [Tune Genie Agent quality](<tune_quality/_index.md>) | Add metrics, business rules, and verified answers to improve Genie One response quality. |

## Manage Genie budgets

Starting July 8, 2026 at 00:00 UTC, Genie Code is billed following a pay-as-you-go pricing model that includes a per-user free monthly allowance. Account admins can [manage budgets and cost controls for Genie](<budgets/_index.md>). For more details on pricing, see [Databricks pricing](https://www.databricks.com/product/pricing/genie).

Genie One and Genie Agents usage by users is free through January 31, 2027. Service principals are excluded from the promotion, and their usage is billed.
