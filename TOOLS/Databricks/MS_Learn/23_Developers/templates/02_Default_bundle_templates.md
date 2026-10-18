---
id: "TOOLS/Databricks/MS_Learn/23_Developers/templates/02_Default_bundle_templates"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles project templates - Default bundle templates

[← Create a bundle using a template](<01_Create_a_bundle_using_a_template.md>) · [Custom bundle templates →](<03_Custom_bundle_templates.md>) · section 2/10 of [Declarative Automation Bundles project templates](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn about the syntax and commands for creating and using bundle templates. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/templates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides the following default bundle templates:

| Template | Description |
| --- | --- |
| `default-minimal` | A template for creating an empty bundle. This template contains only required files and no sample code, and also configures essential catalog variables. This allows you to quickly create new bundle projects. See [default-minimal](https://github.com/databricks/cli/tree/main/libs/template/templates/default-minimal). |
| `default-python` | A template for using Python with Databricks. This template creates a bundle with a job and an ETL pipeline and requires [uv](https://pypi.org/project/uv/). See [default-python](https://github.com/databricks/cli/tree/main/libs/template/templates/default-python). |
| `default-scala` | A template for using Scala with Databricks. This template creates a bundle that builds a Scala JAR that is configured to deploy to serverless compute. See [default-scala](https://github.com/databricks/cli/tree/main/libs/template/templates/default-scala). |
| `default-sql` | A template for using SQL with Databricks. This template contains a configuration file that defines a job that runs SQL queries on a SQL warehouse. See [default-sql](https://github.com/databricks/cli/tree/main/libs/template/templates/default-sql). |
| `dbt-sql` | A template which leverages dbt-core for local development and bundles for deployment. This template contains the configuration that defines a job with a dbt task, as well as a configuration file that defines dbt profiles for deployed dbt jobs. See [dbt-sql](https://github.com/databricks/cli/tree/main/libs/template/templates/dbt-sql). |
| `mlops-stacks` | An advanced full stack template for starting new MLOps Stacks projects. See [mlops-stacks](https://github.com/databricks/mlops-stacks) and [Declarative Automation Bundles for MLOps Stacks](<../mlops_stacks/_index.md>). |
| `pydabs` | A modified version of the `default-python` template that uses [Python for bundle configuration](<../python_f37fab/_index.md>) instead of YAML. See [pydabs](https://github.com/databricks/cli/tree/main/libs/template/templates/pydabs). |
