---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_wheel/03_Build_the_whl_using_Poetry_or_setu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python-wheel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a Python wheel file using Declarative Automation Bundles - Build the whl using Poetry or setuptools

[← Create the bundle using a template](<02_Create_the_bundle_using_a_template.md>) · [overview ↑](<_index.md>) · section 3/3 of [Build a Python wheel file using Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to build and deploy Python wheel files in Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python-wheel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python-wheel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use `databricks bundle init` with the default-python template, a bundle is created that shows how to configure a bundle that builds a Python wheel using `uv` and `pyproject.toml`. However, you may want to use Poetry or `setuptools` instead to build a wheel.

### Install Poetry or setuptools

1. Install Poetry or `setuptools`:

   #### Poetry

   - [Install Poetry](https://python-poetry.org/docs/#installation), version 1.6 or above, if it is not already installed. To check your installed version of Poetry, run the command `poetry -V` or `poetry --version`.
   - Make sure you have Python version 3.10 or above installed. To check your version of Python, run the command `python -V` or `python --version`.

   #### Setuptools

   Install the `wheel` and `setuptools` packages if they are not already installed, by running the following command:

   ```bash
   pip3 install --upgrade wheel setuptools
   ```
2. If you intend to store this bundle with a Git provider, add a `.gitignore` file in the project's root, and add the following entries to this file:

   #### Poetry

   ```
   .databricks
   dist
   ```

   #### Setuptools

   ```
   .databricks
   build
   dist
   src/my_package/my_package.egg-info
   ```

### Add build files

1. In your bundle's root, create the following folders and files, depending on whether you use Poetry or `setuptools` for building Python wheel files:

   #### Poetry

   ```
   ├── src
   │     └── my_package
   │           ├── __init__.py
   │           ├── main.py
   │           └── my_module.py
   └── pyproject.toml
   ```

   #### Setuptools

   ```
   ├── src
   │     └── my_package
   │           ├── __init__.py
   │           ├── main.py
   │           └── my_module.py
   └── setup.py
   ```
2. Add the following code to the `pyproject.toml` or `setup.py` file:

   #### Pyproject.toml

   ```
   [tool.poetry]
   name = "my_package"
   version = "0.0.1"
   description = "<my-package-description>"
   authors = ["my-author-name <my-author-name>@<my-organization>"]

   [tool.poetry.dependencies]
   python = "^3.10"

   [build-system]
   requires = ["poetry-core"]
   build-backend = "poetry.core.masonry.api"

   [tool.poetry.scripts]
   main = "my_package.main:main"
   ```

   - Replace `my-author-name` with your organization's primary contact name.
   - Replace `my-author-name>@<my-organization` with your organization's primary email contact address.
   - Replace `<my-package-description>` with a display description for your Python wheel file.

   #### Setup.py

   ```python
   from setuptools import setup, find_packages

   import src

   setup(
     name = "my_package",
     version = "0.0.1",
     author = "<my-author-name>",
     url = "https://<my-url>",
     author_email = "<my-author-name>@<my-organization>",
     description = "<my-package-description>",
     packages=find_packages(where='./src'),
     package_dir={'': 'src'},
     entry_points={
       "packages": [
         "main=my_package.main:main"
       ]
     },
     install_requires=[
       "setuptools"
     ]
   )
   ```

   - Replace `https://<my-url>` with your organization's URL.
   - Replace `<my-author-name>` with your organization's primary contact name.
   - Replace `<my-author-name>@<my-organization>` with your organization's primary email contact address.
   - Replace `<my-package-description>` with a display description for your Python wheel file.

### Add artifacts bundle configuration

1. Add the `artifacts` mapping configuration to your `databricks.yml` to build the `whl` artifact:

   #### Poetry

   This configuration runs the `poetry build` command and indicates the path to the `pyproject.toml` file is in the same directory as the `databricks.yml` file.

   Note

   If you have already built a Python wheel file and just want to deploy it, then modify the following bundle configuration file by omitting the `artifacts` mapping. The Databricks CLI will then assume that the Python wheel file is already built and will automatically deploy the files that are specified in the `libraries` array's `whl` entries.

   ```yaml
   bundle:
     name: my-wheel-bundle

   artifacts:
     default:
       type: whl
       build: poetry build
       path: .

   resources:
     jobs:
       wheel-job:
         name: wheel-job
         tasks:
           - task_key: wheel-task
             new_cluster:
               spark_version: 13.3.x-scala2.12
               node_type_id: Standard_DS3_v2
               data_security_mode: USER_ISOLATION
               num_workers: 1
             python_wheel_task:
               entry_point: main
               package_name: my_package
             libraries:
               - whl: ./dist/*.whl

   targets:
     dev:
       workspace:
       host: <workspace-url>
   ```

   #### Setuptools

   This configuration runs the `setuptools` command and indicates the path to the `setup.py` file is in the same directory as the `databricks.yml` file.

   ```yaml
   bundle:
     name: my-wheel-bundle

   artifacts:
     default:
       type: whl
       build: python3 setup.py bdist wheel
       path: .

   resources:
     jobs:
       wheel-job:
         name: wheel-job
         tasks:
           - task_key: wheel-task
             new_cluster:
               spark_version: 13.3.x-scala2.12
               node_type_id: Standard_DS3_v2
               data_security_mode: USER_ISOLATION
               num_workers: 1
             python_wheel_task:
               entry_point: main
               package_name: my_package
             libraries:
               - whl: ./dist/*.whl

   targets:
     dev:
       workspace:
       host: <workspace-url>
   ```
