---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_f37fab/02_Create_a_project_from_the_template"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration in Python - Create a project from the template

[← Requirements](<01_Requirements.md>) · [Deploy and run jobs or pipelines →](<03_Deploy_and_run_jobs_or_pipelines.md>) · section 2/8 of [Bundle configuration in Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to work with Python support for Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a new Python support for Declarative Automation Bundles project, initialize a bundle using the `pydabs` template:

```bash
databricks bundle init pydabs
```

When prompted, give your project a name, such as `my_pydabs_project`, and accept the inclusion of a notebook and Python package.

Now create a new virtual environment in your new project folder:

```bash
cd my_pydabs_project
uv sync
```

By default, the template includes an example of a job defined as Python in the `resources/my_pydabs_project_job.py` file:

```python
from databricks.bundles.jobs import Job

my_pydabs_project_job = Job.from_dict(
    {
        "name": "my_pydabs_project_job",
        "tasks": [
            {
                "task_key": "notebook_task",
                "notebook_task": {
                    "notebook_path": "src/notebook.ipynb",
                },
            },
        ],
    },
)
```

The `Job.from_dict` function accepts a Python dictionary using the same format as YAML. Resources can be also constructed using dataclass syntax:

```python
from databricks.bundles.jobs import Job, Task, NotebookTask

my_pydabs_project_job = Job(
    name="my_pydabs_project_job",
    tasks=[
        Task(
            task_key="notebook_task",
            notebook_task=NotebookTask(
                notebook_path="src/notebook.ipynb",
            ),
        ),
    ],
)
```

Python files are loaded through an entry point specified in the `python` section in `databricks.yml`:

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

By default, `resources/__init__.py` contains a function that loads all Python files in the resources package.

```python
from databricks.bundles.core import (
    Bundle,
    Resources,
    load_resources_from_current_package_module,
)

def load_resources(bundle: Bundle) -> Resources:
    """
    'load_resources' function is referenced in databricks.yml and is responsible for loading
    bundle resources defined in Python code. This function is called by Databricks CLI during
    bundle deployment. After deployment, this function is not used.
    """

    # the default implementation loads all Python files in 'resources' directory
    return load_resources_from_current_package_module()
```
