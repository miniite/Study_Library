---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-code/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Code

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-code/)

<!-- explainer:start -->
> **From Microsoft Learn** - Genie Code is the AI coding and data assistant for developers in Azure Databricks. It writes and runs code, builds pipelines and dashboards, and debugs errors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-code/](https://learn.microsoft.com/en-us/azure/databricks/genie-code/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Starting July 8, 2026 at 00:00 UTC, Genie Code is billed following a pay-as-you-go pricing model that includes a per-user free monthly allowance. Account administrators can [manage budgets and cost controls for Genie](<budgets/_index.md>). For more information about pricing, see [Databricks pricing](https://www.databricks.com/product/pricing/genie).

Genie One and Genie Agents usage by users is free through January 31, 2027. Service principals are excluded from the promotion, and their usage is billed.

Genie Code is the AI coding and data assistant for developers and technical practitioners in the Azure Databricks workspace. It generates and runs code, builds pipelines and AI/BI dashboards, debugs errors, and works directly with Unity Catalog tables, columns, and lineage to accelerate multi-step data work. It runs in notebooks, the SQL editor, the Lakeflow Pipelines Editor, AI/BI dashboards, and MLflow, and chats persist as you navigate between pages.

Genie Code is an autonomous agent. It plans solutions, retrieves relevant context, runs code, uses cell outputs to improve results, and fixes errors automatically. By default, an AI classifier approves the tool actions that carry out your request and is designed to block actions that go beyond it. To approve each action yourself, see [Approve tool actions](<navigate_genie_code/_index.md>). If you want a direct conversational response without autonomous task execution, say so in your prompt, for example, "Just explain this to me, don't run any code."

Genie Code is governed by your Unity Catalog permissions, so it can only access data and perform operations that you have permissions for. Fair usage limits prevent abuse but do not affect most users.

To complete tasks, Genie Code sends your prompt and relevant context to the model, including table and column names, descriptions, the code you are working with, data samples from tables, and cell outputs, all within your Unity Catalog permissions. For details, see  [Data sent to the models](<databricks_ai_trust/_index.md>).

Genie Code is part of the Genie family of AI experiences. Business users who want a simplified chat interface to ask data questions, explore dashboards, and run apps should use [Genie One](<genie_one/_index.md>). Data teams configuring trusted data, metrics, and business rules for domain-specific environments should see [Genie Agents](<genie_agents.md>). For privacy, trust, and security details, see [Databricks AI assistive features trust and safety](<databricks_ai_trust/_index.md>).

## Requirements

To use Genie Code's agentic capabilities, your workspace needs the following:

- Partner-powered AI features enabled for both the account and workspace. See [Partner-powered AI features](<partner_powered.md>).
- Your workspace must be in a supported region. Genie Code is a [Designated Service](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services) that uses Geos to manage data residency. See [Geo availability](<genie_code.md#geo-availability>).

If partner-powered AI features are disabled, Genie Code is still available but without its agentic capabilities, using a Databricks-hosted model.

Tip

Genie Code has a full page command center experience, where the active chat is shown prominently, surfacing notebooks and files alongside it as tabs when needed. Start work directly from Genie Code rather than from an asset like a notebook, run multiple chats in parallel, and personalize Genie Code with skills, instructions, and MCP servers. See [Full page Genie Code](<navigate_genie_code/_index.md>).

## Demo video

See Genie Code in action in this demo video.

## Explore Genie Code

| Topic | Description |
| --- | --- |
| [Navigate Genie Code](<navigate_genie_code/_index.md>) | Open Genie Code and work in the chat pane, the full page command center, settings, and chats. |
| [Features and capabilities](<features_capabilities.md>) | See how Genie Code helps with code, answers questions from documentation, and works across notebooks, pipelines, dashboards, and MLflow. |

## Customize and improve Genie Code

| Topic | Description |
| --- | --- |
| [Add custom instructions](<instructions.md>) | Guide how Genie Code responds with user and workspace instructions. |
| [Remember context across sessions](<memory.md>) | Let Genie Code remember useful context across sessions and recall it when relevant. |
| [Agent skills](<skills/_index.md>) | Add reusable user and workspace skills that Genie Code applies to tasks. |
| [Connect to MCP servers](<mcp/_index.md>) | Connect Genie Code to external tools using MCP servers and built-in connectors. |
| [Improve Genie Code responses](<tips.md>) | Follow tips and best practices to get better results from Genie Code. |
| [Measure Genie Code impact](<impact.md>) | Track Genie Code adoption and impact across your organization. |

## Geo availability of Genie Code features

Genie Code is a [Designated Service](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services) that uses Geos to manage data residency when processing customer content. To learn more about the availability of Genie Code features in different geographic areas, see [Databricks Designated Services](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services).

Tip

If you can't enable Genie Code, you might need to disable **Enforce data processing within workspace Geography for AI features**. See [Enable cross-Geo processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#enable-cross-geo-processing).
