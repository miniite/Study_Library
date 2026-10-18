---
id: "TOOLS/Databricks/MS_Learn/11_Genie/budgets/01_How_Genie_billing_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/budgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage budgets and cost controls for Genie - How Genie billing works

[← overview](<_index.md>) · [Create a budget for Genie →](<02_Create_a_budget_for_Genie.md>) · section 1/4 of [Manage budgets and cost controls for Genie](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Set budgets in Unity Gateway to monitor and control spending on Genie usage across users, groups, and workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/budgets](https://learn.microsoft.com/en-us/azure/databricks/genie/budgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code uses a pay-as-you-go pricing model:

- **Free monthly usage**: Each user receives a free amount of LLM usage every month. The free usage applies to identified users, not service principals.
- **Pay-as-you-go usage**: Usage beyond the free amount is billed in DBUs based on the underlying LLM usage.

Budgets apply to pay-as-you-go usage. You cannot use a budget to remove a user's free monthly usage.

For current pricing and the free usage amount, see the [Azure Databricks pricing page](https://www.databricks.com/product/pricing).

## Requirements

- You must be an account admin to create and manage budgets.

To delegate who can view and manage a budget, grant budget roles to other users, groups, or service principals. See [Manage budget permissions](<../../25_Administration/budget_permissions.md>).
