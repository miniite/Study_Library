---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_f37fab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration in Python

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to work with Python support for Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Python support for Declarative Automation Bundles extends [Declarative Automation Bundles](<../bundles_ac2b9f.md>) with additional capabilities that apply during bundle deployment so that you can:

- Define resources in Python code. These definitions can coexist with [resources defined in YAML](<../resources/_index.md>).
- Dynamically create resources during bundle deployment using metadata. See [Create resources using metadata](#metadata).
- Modify resources defined in YAML or Python during bundle deployment. See [Modify resources defined in YAML or Python](#modify).

  Tip

  You can also modify bundle resources at runtime using features such as the [if/else condition\_task](<../job_task_types.md#condition>) or [for\_each\_task](<../job_task_types.md#for-each>) for jobs.

Reference documentation for the Python support for Declarative Automation Bundles [databricks-bundles package](https://pypi.org/project/databricks-bundles) is available at <https://databricks.github.io/cli/python/>.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create a project from the template](<02_Create_a_project_from_the_template.md>)
3. [Deploy and run jobs or pipelines](<03_Deploy_and_run_jobs_or_pipelines.md>)
4. [Update existing bundles](<04_Update_existing_bundles.md>)
5. [Convert existing jobs into Python](<05_Convert_existing_jobs_into_Python.md>)
6. [Create resources using metadata](<06_Create_resources_using_metadata.md>)
7. [Access bundle variables](<07_Access_bundle_variables.md>)
8. [Modify resources defined in YAML or Python](<08_Modify_resources_defined_in_YAML_o.md>)
