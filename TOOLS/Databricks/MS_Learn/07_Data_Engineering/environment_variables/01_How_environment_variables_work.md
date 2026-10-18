---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/environment_variables/01_How_environment_variables_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure environment variables for serverless jobs - How environment variables work

[← overview](<_index.md>) · [Use `.env` files →](<02_Use_env_files.md>) · section 1/4 of [Configure environment variables for serverless jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to configure environment variables for application code that runs in serverless Lakeflow Jobs tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables](https://learn.microsoft.com/en-us/azure/databricks/jobs/environment-variables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Environment variable entries are defined at the job level. Each entry has a unique key and contains inline variables, paths to `.env` files, or both. An entry works with all serverless task types. An entry key can contain only letters, numbers, hyphens, and underscores. Each inline variable name must start with a letter or underscore and can contain only letters, numbers, and underscores.

Each task selects a single environment variable entry with `environment_variables_key` and receives only that entry's variables. Entries are never combined, and one entry can't inherit from another. A task that omits `environment_variables_key` receives no environment variables.

Environment variables are available only to application code that runs in the task process. They aren't available to Spark execution logic.

## Requirements

- A workspace admin has turned on **Environment variables in Lakeflow Jobs** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
- Tasks that run on serverless environment version 5 and above.
- For `.env` files, the job's **Run as** identity must have read access to each file.
- For secret references, the job's **Run as** identity must have at least `READ` permission on each referenced secret scope. See [Secret ACLs](<../../26_Security_compliance/access_control/_index.md>).

## Limitations

User-defined functions (UDFs) can't read environment variables, because UDFs run in Spark execution logic rather than the task process.

Only workspace-level Azure Databricks secrets are supported. Support for Unity Catalog secrets is coming soon.

The following limits apply:

| Configuration | Limit |
| --- | --- |
| Environment variable entries per job | 10 |
| Entry key | 1–100 characters; must match `^[\w-_]+$` |
| Inline variables per entry | 20 |
| Inline variable name | 1–256 characters; must match `^[A-Za-z_][A-Za-z0-9_]*$` |
| Inline variable value | 512 characters |
| `.env` files per entry | 5 |
| File path | 1,024 characters |
| File size | 32 KiB (32,768 bytes) |
| Line size in a file | 1 KiB (1,024 bytes), measured in UTF-8 bytes |
