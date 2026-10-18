---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_f37fab/04_Update_existing_bundles"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration in Python - Update existing bundles

[← Deploy and run jobs or pipelines](<03_Deploy_and_run_jobs_or_pipelines.md>) · [Convert existing jobs into Python →](<05_Convert_existing_jobs_into_Python.md>) · section 4/8 of [Bundle configuration in Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to work with Python support for Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To update existing bundles, model the project template structure as described in [Create a project from a template](#template). Existing bundles with YAML can be updated to include resources defined as Python code by adding a `python` section in `databricks.yml`:

```yaml
python:
  # Activate the virtual environment before loading resources defined in
  # Python. If disabled, it defaults to using the Python interpreter
  # available in the current shell.
  venv_path: .venv
  # Functions called to load resources defined in Python.
  # See resources/__init__.py
  resources:
    - 'resources:load_resources'
```

The specified [virtual environment](https://docs.python.org/3/library/venv.html) must contain the installed [databricks-bundles](https://pypi.org/project/databricks-bundles) PyPi package.

```bash
pip install databricks-bundles==0.275.0
```

The resources folder must contain `__init__.py` file:

```python
from databricks.bundles.core import (
    Bundle,
    Resources,
    load_resources_from_current_package_module,
)

def load_resources(bundle: Bundle) -> Resources:
    """
    'load_resources' function is referenced in databricks.yml and
    is responsible for loading bundle resources defined in Python code.
    This function is called by Databricks CLI during bundle deployment.
    After deployment, this function is not used.
    """

    # default implementation loads all Python files in 'resources' folder
    return load_resources_from_current_package_module()
```
