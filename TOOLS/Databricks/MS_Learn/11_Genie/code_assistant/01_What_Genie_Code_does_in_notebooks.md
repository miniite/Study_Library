---
id: "TOOLS/Databricks/MS_Learn/11_Genie/code_assistant/01_What_Genie_Code_does_in_notebooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/code-assistant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get coding help from Genie Code - What Genie Code does in notebooks

[← overview](<_index.md>) · [Genie Code command shortcuts for notebooks →](<02_Genie_Code_command_shortcuts_for_n.md>) · section 1/3 of [Get coding help from Genie Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Use Genie Code in Databricks notebooks to generate, explain, optimize, and debug Python and SQL code from natural-language prompts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/code-assistant](https://learn.microsoft.com/en-us/azure/databricks/notebooks/code-assistant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code is an AI assistant you interact with conversationally in Azure Databricks. Describe a task in English, and Genie Code generates Python code or SQL queries, explains complex code, and fixes errors automatically. Genie Code uses Unity Catalog metadata to understand your tables, columns, descriptions, and popular data assets across your company and provide personalized responses.

Genie Code can help you with the following tasks:

- Generate code.
- Debug code, including identifying and suggesting fixes for errors.
- Transform, optimize, and refactor code.
- Explain code.
- Help you find relevant information in the Azure Databricks documentation.

For information about the models that power Genie Code, see [Partner-powered AI features](<../partner_powered.md>). For general information about Genie Code, see [Genie Code](<../genie_code.md>).

## Run code in Genie Code on serverless compute

You can run code directly from the Genie Code side panel. Genie Code uses serverless compute by default, which is the default compute on Databricks.

If you’re on a page that already has a compute resource selected (for example, notebooks or the SQL editor), Genie Code automatically uses that compute instead. For information about compute types, see [Compute](<../../18_Compute/compute.md>).

If you don't have access to serverless compute, you must have a compute instance available to run code in the Genie Code panel.
