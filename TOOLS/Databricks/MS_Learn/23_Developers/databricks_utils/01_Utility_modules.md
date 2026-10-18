---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utils/01_Utility_modules"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities ( dbutils ) reference - Utility modules

[← overview](<_index.md>) · [Command help →](<02_Command_help.md>) · section 1/9 of [Databricks Utilities ( dbutils ) reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Understand and learn how to use Databricks Utilities to work with files, object storage, and secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the Databricks Utilities modules, which you can retrieve using `dbutils.help()`.

| Module | Description |
| --- | --- |
| [data](#dbutils-data) | Utilities for understanding and interacting with datasets (EXPERIMENTAL) |
| [fs](#dbutils-fs) | Utilities for accessing the Databricks file system (DBFS) |
| [jobs](#dbutils-jobs) | Utilities for leveraging job features |
| [library](#dbutils-library) | Deprecated. Utilities for managing session-scoped libraries |
| [notebook](#dbutils-workflow) | Utilities for managing the control flow of notebooks (EXPERIMENTAL) |
| [secrets](#dbutils-secrets) | Utilities for leveraging secrets within notebooks |
| [widgets](#dbutils-widgets) | Utilities for parameterizing notebooks. |
| [api](#dbutils-api) | Utilities for managing application builds |
