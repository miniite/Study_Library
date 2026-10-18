---
id: "TOOLS/Databricks/MS_Learn/11_Genie/code_execution"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/code-execution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code execution in Genie One

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-one/code-execution)

<!-- explainer:start -->
> **From Microsoft Learn** - Genie One runs code in a secure, isolated sandbox to perform advanced analyses and create documents, using the permissions you already have.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/code-execution](https://learn.microsoft.com/en-us/azure/databricks/genie-one/code-execution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Genie One can perform more complex work beyond SQL, including more advanced analyses and document types. Code runs on your behalf in a secure, isolated sandbox using your existing permissions, so Unity Catalog governance and data access controls continue to apply. Before it runs code, Genie One confirms that the code matches your request.

For example, it can:

- Run advanced analyses, such as statistical analysis, forecasting, and what-if scenarios.
- Work with data from [files you upload](<chat/08_Upload_a_file.md#upload-a-file>), such as CSV and Excel files.

Tip

Tell Genie One to do this for you:

```
From the sales data in this chat, forecast revenue for the next four quarters and chart the trend.
```

## Permissions and governance

Code execution doesn't grant any new permissions. Because code runs as you, what Genie One can do with it depends on the data access and [entitlements](<../26_Security_compliance/entitlements.md>) you already have. If a request falls outside your permissions, Genie One stops and explains why.

## Code execution in scheduled tasks

Because [scheduled tasks](<chat/04_Scheduled_tasks.md#scheduled-tasks>) run when you aren't present, they handle code execution differently:

- Code execution is allowed by default. Describe what the task is allowed to do in the task instructions.
- On each run, Genie One checks the generated code against those instructions. If the code is consistent with the instructions, Genie One runs it. If it can't confirm that the code matches, it declines to run the code.

## Billing

Code execution runs on serverless compute and is billed as sandbox usage.

## Additional resources

- [Chat in Genie One](<chat/_index.md>)
- [Use Genie One](<genie_one/_index.md>)
