---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_f37fab/06_Create_resources_using_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration in Python - Create resources using metadata

[← Convert existing jobs into Python](<05_Convert_existing_jobs_into_Python.md>) · [Access bundle variables →](<07_Access_bundle_variables.md>) · section 6/8 of [Bundle configuration in Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to work with Python support for Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The default implementation of the `load_resources` function loads Python files in the `resources` package. You can use Python to create resources programmatically. For example, you can load configuration files and create jobs in a loop:

```python
from databricks.bundles.core import (
    Bundle,
    Resources,
    load_resources_from_current_package_module,
)

from databricks.bundles.jobs import Job

def create_job(country: str):
    my_notebook = {
        "task_key": "my_notebook",
        "notebook_task": {
            "notebook_path": "files/my_notebook.py",
        },
    }

    return Job.from_dict(
        {
            "name": f"my_job_{country}",
            "tasks": [my_notebook],
        }
    )

def load_resources(bundle: Bundle) -> Resources:
    resources = load_resources_from_current_package_module()

    for country in ["US", "NL"]:
        resources.add_resource(f"my_job_{country}", create_job(country))

    return resources
```
