---
id: "TOOLS/Databricks/MS_Learn/11_Genie/consumption_guide/06_Budget_scope_and_Genie_products"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie consumption guide - Budget scope and Genie products

[← Phase 3: Set budgets by persona](<05_Phase_3_Set_budgets_by_persona.md>) · [Best practices for efficient Genie Code usage →](<07_Best_practices_for_efficient_Genie.md>) · section 6/8 of [Genie consumption guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Plan and govern enterprise Genie spend: run a usage discovery period, define persona tiers, and set budgets to prevent surprise costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide](https://learn.microsoft.com/en-us/azure/databricks/genie/consumption-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All Genie products share the `databricks-product: genie` resource tag, so a single budget covers Genie Code, Genie One, and Genie Agents together, and you can't scope a budget to an individual Genie product. During the promotional period, only Genie Code is billable, so budgets effectively cover Genie Code spend, while Genie One and Genie Agents usage is free.

To align limits with different usage patterns, scope per-user overrides to user groups that reflect how each group works. For example, give a data engineering group a higher overall Genie threshold than a business analyst group. When a user belongs to multiple groups, the most permissive override within a budget applies.

Budgets track large language model (LLM) usage only. Compute used to run the queries Genie generates, such as a SQL warehouse, is billed separately and doesn't count against a Genie budget.
