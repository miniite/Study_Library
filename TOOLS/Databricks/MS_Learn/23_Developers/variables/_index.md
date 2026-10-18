---
id: "TOOLS/Databricks/MS_Learn/23_Developers/variables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/variables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Substitutions and variables in Declarative Automation Bundles

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/variables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about substitutions and how to define custom variables in Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/variables](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/variables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Declarative Automation Bundles (formerly known as Databricks Asset Bundles) supports substitutions and custom variables, which make your bundle configuration files more modular and reusable. Both substitutions and custom variables enable dynamic retrieval of values so that settings can be determined at the time a bundle is deployed and run.

Tip

You can also use dynamic value references for job parameter values to pass context about a job run to job tasks. See [Dynamic value references](<../../07_Data_Engineering/dynamic_value_references/_index.md>) and [Parameterize jobs](<../../07_Data_Engineering/parameters_60d125.md>).

## Sections (read in order)

1. [Substitutions](<01_Substitutions.md>)
2. [Custom variables](<02_Custom_variables.md>)
3. [Output substitution and variable values](<03_Output_substitution_and_variable_v.md>)
