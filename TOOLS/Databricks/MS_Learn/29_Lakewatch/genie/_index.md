---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/genie"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Investigate with Genie

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Databricks Genie with Lakewatch to triage security alerts, write detection logic, and investigate threats in natural language.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

[Databricks Genie](<../../11_Genie/genie.md>) brings natural-language data assistance to Lakewatch. You'll mainly use two parts of the Genie family:

- **[Genie Code](<../../11_Genie/genie_code.md>)** is an AI assistant embedded across the Lakewatch UI. Use it for quick, context-aware help: writing SQL, building detection rules, and exploring datasources. Click **Genie** in the left-hand menu, or the Genie icon in the upper-right corner, to open it alongside any page.
- **[Genie Agents](<../../11_Genie/genie_agents.md>)** (formerly Genie spaces) are dedicated environments for deep, multi-step investigations powered by the Genie Research Agent.

This page covers using both for Lakewatch security workflows. For what Genie is, how it's billed, and general setup, follow the links above.

## Sections (read in order)

1. [Triage alerts with Genie](<01_Triage_alerts_with_Genie.md>)
2. [Configure a Genie Agent for threat intel](<02_Configure_a_Genie_Agent_for_threat.md>)
3. [Genie Code example prompts](<03_Genie_Code_example_prompts.md>)
