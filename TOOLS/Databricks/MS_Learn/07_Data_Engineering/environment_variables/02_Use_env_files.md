---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/environment_variables/02_Use_env_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure environment variables for serverless jobs - Use `.env` files

[← How environment variables work](<01_How_environment_variables_work.md>) · [Use secrets →](<03_Use_secrets.md>) · section 2/4 of [Configure environment variables for serverless jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to configure environment variables for application code that runs in serverless Lakeflow Jobs tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables](https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can load environment variables from [workspace files](<../../06_Data_guides/workspace.md>) (`/Workspace/...`) or files in Unity Catalog [volumes](<../../06_Data_guides/volumes/_index.md>) (`/Volumes/...`). Add the file paths to an entry's **Files** list in the UI or its `spec.files` array in the Jobs API. Files are read when a task starts, rather than when you create or update the job.

For serverless jobs, Azure Databricks uses its own `.env` file format. The following rules apply:

- Define one variable per line as `KEY=VALUE`, with no leading whitespace or spaces before the `=`.
- Variable names must start with an ASCII letter or underscore. The remaining characters can be ASCII letters, digits, or underscores.
- Everything after the first `=` is the value, including spaces and additional `=` characters. Empty values are allowed. Values can contain Unicode text. Save the file using UTF-8 encoding.
- Blank and whitespace-only lines are ignored. To add a comment, put `#` as the first character of the line.

For example, an `execution.env` file can contain:

```text
# Application configuration
APP_ENV=production
REGION=us-west-2
GREETING=こんにちは
OPTIONAL_VALUE=
```

This format doesn't interpret quotation marks, escape sequences, inline comments, or variable references such as `${OTHER_VARIABLE}`. These characters remain part of the value. For example, `APP_ENV="production"` includes the quotation marks in the value. An `export` prefix is invalid.

Secret references use a separate syntax and are resolved after the file and inline variables are combined. See [Use secrets](#use-secrets).

If a variable has multiple definitions:

- Within a file, the last definition takes precedence.
- Across files, a file listed later overrides values from files listed earlier.
- Inline variables override values from files.

For example, if a file defines `LOG_LEVEL=DEBUG` and the entry also defines the inline variable `LOG_LEVEL=INFO`, the task receives `LOG_LEVEL=INFO`.

If a file contains an invalid line or exceeds a file or line size limit, the task fails.
