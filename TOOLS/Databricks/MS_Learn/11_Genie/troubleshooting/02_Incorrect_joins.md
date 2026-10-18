---
id: "TOOLS/Databricks/MS_Learn/11_Genie/troubleshooting/02_Incorrect_joins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Genie Agents - Incorrect joins

[← Misunderstood business jargon + Incorrect table or column usage](<01_Misunderstood_business_jargon_Inco.md>) · [Column comments not syncing from foreign tables →](<03_Column_comments_not_syncing_from_f.md>) · section 2/8 of [Troubleshoot Genie Agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Resolve common Genie Agent problems: misunderstood business jargon, incorrect table or column usage, wrong filter values, and token-limit truncation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If foreign key references are not defined in Unity Catalog, your agent might not know how to join different tables together.

Try implementing one or more of the following solutions:

- Define foreign key references in your Unity Catalog when possible. See [CONSTRAINT clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-constraint).
- If your tables' foreign key relationships are not specified in Unity Catalog, define join relationships in your Genie Agent's knowledge store. This strategy is helpful for more complex join scenarios like self-joins, or if you don't have sufficient permission to modify the underlying tables. See  [Define join relationships](<../tune_quality/_index.md>).
- Provide example queries where you join tables together in standard ways.

If none of these resolve the problem, pre-join the table into a view and use that as input for the agent instead.
