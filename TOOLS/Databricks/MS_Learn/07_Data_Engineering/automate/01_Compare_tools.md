---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/automate/01_Compare_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/automate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate job creation and management - Compare tools

[← overview](<_index.md>) · [Get started with the Databricks CLI →](<02_Get_started_with_the_Databricks_CL.md>) · section 1/5 of [Automate job creation and management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Automate Lakeflow Jobs creation and management with the Databricks CLI, the Databricks SDKs, and the REST API, and view existing jobs as code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/automate](https://learn.microsoft.com/en-us/azure/databricks/jobs/automate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table compares the Databricks CLI, the Databricks SDKs, and the REST API for programmatically creating and managing jobs. To learn about all available developer tools, see [Developer tools use cases](<../../23_Developers/dev_tools.md>).

| Tool | Description |
| --- | --- |
| [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) | Access Databricks functionality using the Databricks command-line interface (CLI), which wraps the REST API. Use the CLI for one-off tasks such as experimentation, shell scripting, and invoking the REST API directly |
| [Databricks SDKs](<../../23_Developers/sdks.md>) | Develop applications and create custom Databricks workflows using a Databricks SDK, available for Python, Java, Go, or R. Instead of sending REST API calls directly using curl or Postman, you can use an SDK to interact with Databricks. |
| [Databricks REST API](https://docs.databricks.com/api/workspace/introduction) | If none of the above options work for your specific use case, you can use the Databricks REST API directly. Use the REST API directly for use cases such as automating processes where an SDK in your preferred programming language is not currently available. |
