---
id: "TOOLS/Databricks/MS_Learn/23_Developers/developers/04_Manage_infrastructure_and_resource"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/developers/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop on Databricks - Manage infrastructure and resources

[← Connect to Databricks](<03_Connect_to_Databricks.md>) · [Engage with the Databricks developer community →](<05_Engage_with_the_Databricks_develop.md>) · section 4/5 of [Develop on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about Databricks APIs and tools for developing collaborative data science, data engineering, and data analysis solutions in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/developers/](https://learn.microsoft.com/en-us/azure/databricks/developers/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Developers and data engineers can choose from the following tools to automate the provisioning and managing of infrastructure and resources. These tools support both simple and complicated CI/CD pipeline scenarios.

For tool usage recommendations, see [Developer tools use cases](<../dev_tools.md>).

| Feature | Description |
| --- | --- |
| [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) | Access Azure Databricks functionality using the Databricks command-line interface (CLI). The CLI wraps the [Databricks REST API](<../rest_api/_index.md>), so instead of sending REST API calls directly using curl or Postman, you can use the Databricks CLI to interact with Databricks. Use the CLI from a local terminal or use it from the workspace [web terminal](<../../18_Compute/web_terminal.md>). |
| [Declarative Automation Bundles](<../bundles_ac2b9f.md>) | Define and manage Databricks resources and your CI/CD pipeline using industry-standard development, testing, and deployment best practices for your data and AI projects with Declarative Automation Bundles, which is a feature of the Databricks CLI. |
| [Databricks Terraform provider](<../terraform/_index.md>) | Provision Azure Databricks infrastructure and resources using [Terraform](https://www.terraform.io/). |
| [CI/CD tools](<../ci_cd_c51792/_index.md>) | Integrate popular CI/CD systems and frameworks such as [GitHub Actions](<../github/_index.md>), [Jenkins](<../jenkins/_index.md>), and [Apache Airflow](<../../07_Data_Engineering/use_airflow_with_jobs/_index.md>). |

## Collaborate and share code

Among many other collaboration features in the workspace, Databricks specifically supports developer users that want to collaborate and share code in the workspace with these features:

| Feature | Description |
| --- | --- |
| [UDFs](<../udf/_index.md>) | Develop UDFs (user-defined functions) to reuse and share code. |
| [Git folders](<../repos.md>) | Configure [Git folders](<../repos.md>) to version and source control contributions to your Databricks project files. |
