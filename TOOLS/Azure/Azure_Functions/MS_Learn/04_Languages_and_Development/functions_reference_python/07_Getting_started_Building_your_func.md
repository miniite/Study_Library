---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_python/07_Getting_started_Building_your_func"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer reference guide for Python apps - Getting started + Building your function app - Folder structure

[← Getting started + Building your function app - Organizing with blueprints](<06_Getting_started_Building_your_func.md>) · [Getting started + Building your function app - Triggers and bindings →](<08_Getting_started_Building_your_func.md>) · section 7/16 of [Azure Functions developer reference guide for Python apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/16)** - Understand how to develop, validate, and deploy your Python code projects to Azure Functions using the Python library for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following structure for a Python Azure Functions project:

```cmd
<project_root>/
│
├── .venv/                   # (Optional) Local Python virtual environment
├── .vscode/                 # (Optional) VS Code workspace settings
│
├── function_app.py          # Main function entry point (decorator model)
├── shared/                  # (Optional) Pure helper code with no triggers/bindings
│   └── utils.py
│
├── additional_functions/    # (Optional) Contains blueprints for organizing related Functions
│   └── blueprint_1.py  
│
├── tests/                   # (Optional) Unit tests for your functions
│   └── test_my_function.py
│
├── .funcignore              # Excludes files from being published
├── host.json                # Global function app configuration
├── local.settings.json      # Local-only app settings (not published)
├── requirements.txt         # (Optional) Defines Python dependencies for remote build
├── Dockerfile               # (Optional) For custom container deployment
```

#### Key files and folders

| File / Folder           | Description                                                                                                      | Required for app to run in Azure       |
|-------------------------|------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| `function_app.py`       | Main script where Azure Functions and triggers are defined using decorators.                                     | ✅                                      |
| `host.json`             | Global configuration for all functions in the app.                                                               | ✅                                      |
| `requirements.txt`      | Python dependencies installed during publish when using [remote build](<../python_build_options/02_Remote_build.md#remote-build>).  | ❌ (recommended for package management) |
| `local.settings.json`   | Local-only app settings and secrets (never published).                                                           | ❌ (required for local development)     |
| `.funcignore`           | Specifies files and folders to exclude from deployment (for example, `.venv/`, `tests/`, `local.settings.json`). | ❌ (recommended)                        |
| `.venv/`                | Local virtual environment for Python (excluded from deployment).                                                 | ❌                                      |
| `.vscode/`              | Editor config for Visual Studio Code. Not required for deployment.                                               | ❌                                      |
| `shared/`               | Holds helper code shared across the Function App project                                                         | ❌                                      |
| `additional_functions/` | Used for modular code organization—typically with [blueprints](#organizing-with-blueprints).                     | ❌                                      |
| `tests/`                | Unit tests for your function app. Not published to Azure.                                                        | ❌                                      |
| `Dockerfile`            | Defines a custom container for deployment.                                                                       | ❌                                      |

> **Note**
> Include a `requirements.txt` file when you deploy with [remote build](<../python_build_options/02_Remote_build.md#remote-build>). If you don't use remote build or want to use another file for defining app dependencies, you can perform a [local build](<../python_build_options/03_Local_build.md#local-build>) and deploy the app with prebuilt dependencies.

For more information, see:

- [Unit testing](#unit-testing)
- [Deploy with custom containers](<../../08_Deployment_and_Integration/functions_how_to_custom_container/_index.md>)

---
