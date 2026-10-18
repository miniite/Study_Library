---
id: "TOOLS/Databricks/MS_Learn/11_Genie/troubleshooting/05_Incorrect_time_based_calculations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Genie Agents - Incorrect time-based calculations

[← Metric calculation issues](<04_Metric_calculation_issues.md>) · [Ignoring instructions →](<06_Ignoring_instructions.md>) · section 5/8 of [Troubleshoot Genie Agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Resolve common Genie Agent problems: misunderstood business jargon, incorrect table or column usage, wrong filter values, and token-limit truncation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie might not always be able to infer the timezone represented in the data or the timezone in which your analysis needs to be performed unless you explicitly provide additional guidance.

Include more explicit instructions detailing the original source timezone, the conversion function, and the target timezone. The following examples show how to alter the general instructions for more reliable timezone conversions:

- **Always convert times to a specific timezone**: In this example, assume that the source timestamp is `UTC` and you want results in the `America/Los_Angeles` timezone. Add the following to the instructions, replacing `<timezone-column>` with the appropriate column name:
  - Time zones in the tables are in `UTC`.
  - Convert all timezones using the following function: `convert_timezone('UTC', 'America/Los_Angeles', <timezone-column>)`.
- **Convert non-UTC datetime formats to UTC**: If the workspace default timezone is `UTC` but users in Los Angeles must reference *today* for a specific set of records, add the following to the agent's general instructions:
  - To reference *today*, use `date(convert_timezone('UTC', 'America/Los_Angeles', current_timestamp()))`.

See [`convert_timezone` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/convert_timezone) for more details and syntax.
