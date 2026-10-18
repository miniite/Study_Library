---
id: "TOOLS/Databricks/MS_Learn/11_Genie/troubleshooting/01_Misunderstood_business_jargon_Inco"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Genie Agents - Misunderstood business jargon + Incorrect table or column usage

[← overview](<_index.md>) · [Incorrect joins →](<02_Incorrect_joins.md>) · section 1/8 of [Troubleshoot Genie Agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Resolve common Genie Agent problems: misunderstood business jargon, incorrect table or column usage, wrong filter values, and token-limit truncation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Misunderstood business jargon

Most companies or domains have specific shorthand they use to communicate about business-specific events. For example, when referring to a year, it might always mean the fiscal year, and this fiscal year might start in February or March instead of January. To enable Genie to answer these questions naturally and accurately, include instructions that explicitly map your business jargon to words and concepts Genie can understand. See  [Provide instructions](<../tune_quality/01_Add_SQL_examples_and_instructions.md#provide-instructions>).

If Genie is attempting to pull data from an incorrect table or run analysis on incorrect columns, you might adjust the data in one of the following ways:

- **Provide clear and precise descriptions**: Check your tables and associated metadata to verify that the terminology used there matches the users' terminology in submitted questions. If it does not, refine the description or add an instruction that maps the terminology used in the table to the terminology used in the question.
- **Add example queries**: Provide sample SQL queries that Genie can use to learn how to respond to certain questions. See  [Provide instructions](<../tune_quality/01_Add_SQL_examples_and_instructions.md#provide-instructions>).
- **Remove tables or columns from the agent**: Some tables might include overlapping columns or concepts that make it difficult for Genie to know which data to use in a response. If possible, remove unnecessary or overlapping tables or columns. To hide columns from the Genie Agent UI without changing the underlying data objects, see [Hide or show relevant columns](<../tune_quality/_index.md>).

## Filtering errors

Generated queries often include a `WHERE` clause to filter results according to a specific value. When Genie doesn't have visibility into the data values, it might set the `WHERE` clause to filter for the wrong value. For example, it might try to match the name "California" when the table uses abbreviations like "CA."

For situations like this, verify that relevant columns have **Example values** and **Value dictionaries** enabled. If new data has been added to relevant tables, refresh the values. See  [Prompt matching overview](<../tune_quality/_index.md>).
