---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/de_agent/01_What_is_Genie_Code_for_pipeline_de"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie Code for pipeline development - What is Genie Code for pipeline development?

[← overview](<_index.md>) · [Use Genie Code for pipeline development →](<02_Use_Genie_Code_for_pipeline_develo.md>) · section 1/4 of [Use Genie Code for pipeline development](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Genie Code in the Lakeflow Pipelines Editor builds a pipeline end to end: it edits source files, runs updates, and fixes errors from one prompt.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent](https://learn.microsoft.com/en-us/azure/databricks/ldp/de-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code is an autonomous partner that can automate entire multi-step data engineering workflows in the Lakeflow Pipelines Editor.



Genie Code can plan and generate entire pipelines end-to-end from scratch, or accelerate working on an existing pipeline. The agent works with you to approve its plans and confirm its next steps before proceeding. With your approval, Genie Code can use tools to perform tasks like searching tables, editing a SQL or Python source file, running pipeline updates, and reading pipeline datasets.

Genie Code's access and actions are governed by the user’s permissions. It can only access data that you have access to and perform operations that you have permissions for.

Note

Genie Code adapts its capabilities based on the feature you're using in Azure Databricks. For example, in the Lakeflow Pipelines Editor, Genie Code focuses on pipeline editing and data engineering tasks. In notebooks and the SQL Editor, Genie Code supports data exploration and analysis. See [Use Genie Code for data science](<../../11_Genie/ds_agent.md>) for more information.

## Requirements

To use Genie Code for data engineering, your workspace needs the following:

- Partner-powered AI features enabled for both the account and workspace. See [Partner-powered AI features](<../../11_Genie/partner_powered.md>).
- Your workspace must be in a supported region. Genie Code is a [Designated Service](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services) that uses Geos to manage data residency. See [Geo availability of Genie Code features](<../../11_Genie/genie_code.md#geo-availability>).
