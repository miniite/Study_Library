---
id: "TOOLS/Databricks/MS_Learn/11_Genie/troubleshooting/06_Ignoring_instructions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Genie Agents - Ignoring instructions

[← Incorrect time-based calculations](<05_Incorrect_time_based_calculations.md>) · [Performance issues →](<07_Performance_issues.md>) · section 6/8 of [Troubleshoot Genie Agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Resolve common Genie Agent problems: misunderstood business jargon, incorrect table or column usage, wrong filter values, and token-limit truncation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Even if you have explained your tables and columns in comments and provided general instructions, your agent might still not be using them correctly.

Try one or more of the following strategies:

- Provide example queries that use your tables correctly. Example queries are especially effective for teaching your agent how to use your data.
- Hide irrelevant columns in the Genie Agent. See [Hide or show relevant columns](<../tune_quality/_index.md>).
- Create views from your tables that provide a simpler view of your data.
- Review your instructions and try to focus the agent by removing irrelevant tables or instructions.
- Try starting a new chat. Previous interactions might influence Genie's responses in any given chat, but starting a new chat gives you a blank starting point for testing new instructions.
