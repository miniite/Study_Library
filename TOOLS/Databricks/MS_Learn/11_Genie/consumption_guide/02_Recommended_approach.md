---
id: "TOOLS/Databricks/MS_Learn/11_Genie/consumption_guide/02_Recommended_approach"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie consumption guide - Recommended approach

[← Why usage-based planning matters](<01_Why_usage_based_planning_matters.md>) · [Phase 1: Run a discovery period →](<03_Phase_1_Run_a_discovery_period.md>) · section 2/8 of [Genie consumption guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Plan and govern enterprise Genie spend: run a usage discovery period, define persona tiers, and set budgets to prevent surprise costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide](https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks recommends setting account and workspace ceilings first, and spending time to understand how your organization uses Genie to identify user tiers. Think about optimizing your organization's spend and budget in three phases:

| Phase | Goal | Budget configuration |
| --- | --- | --- |
| [Phase 1: Discovery](#discovery-period) | Learn how your organization actually uses Genie. | Account or workspace shared threshold only. Alert before you block. |
| [Phase 2: Define tiers](#define-tiers) | Group users by observed consumption and business value. | No change yet. Analyze usage and create user groups. |
| [Phase 3: Govern](#set-budgets) | Apply per-tier limits while keeping an account-level safety net. | Shared threshold, plus per-user thresholds and overrides. |

Throughout, prioritize "no surprises" over optimization. Establish visibility and a ceiling first, then optimize spend after you understand your baseline.
