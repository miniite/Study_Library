---
id: "TOOLS/Databricks/MS_Learn/11_Genie/troubleshooting/07_Performance_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Genie Agents - Performance issues

[← Ignoring instructions](<06_Ignoring_instructions.md>) · [Token limit warning →](<08_Token_limit_warning.md>) · section 7/8 of [Troubleshoot Genie Agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Resolve common Genie Agent problems: misunderstood business jargon, incorrect table or column usage, wrong filter values, and token-limit truncation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When Genie needs to generate exceptionally long queries or text responses, it can take a long time to respond or even time out during the thinking phase.

Try one or more of the following actions to improve performance:

- Check query history to identify slow-running queries. Many performance issues can be resolved by optimizing the generated SQL queries rather than modifying the Genie Agent configuration. Review the query execution times and query plans in your SQL warehouse's query history to identify bottlenecks and opportunities for optimization.
- Use trusted assets or views to encapsulate complex queries. See [Trusted assets](<../tune_quality/01_Add_SQL_examples_and_instructions.md#trusted-assets>).
- Reduce the length of your example SQL queries whenever possible.
- Start a new chat if Genie starts to generate slow or failing responses.

## Timeout behavior

Genie cancels SQL queries that take longer than 5 minutes to run, and cancels messages that take longer than 30 minutes to run.

## Unreliable responses to mission-critical questions

Use trusted assets to provide verified answers to specific questions that you expect users to ask. See [Trusted assets](<../tune_quality/01_Add_SQL_examples_and_instructions.md#trusted-assets>).
