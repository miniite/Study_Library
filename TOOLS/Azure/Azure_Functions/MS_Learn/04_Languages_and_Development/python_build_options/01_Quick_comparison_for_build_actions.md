---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/python_build_options/01_Quick_comparison_for_build_actions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build your Python Azure Functions apps - Quick comparison for build actions + Deployment package considerations

[← overview](<_index.md>) · [Remote build →](<02_Remote_build.md>) · section 1/4 of [Build your Python Azure Functions apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Understand how to build and deploy your Python code projects to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options](https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Quick comparison for build actions

| Deployment type                                      | Where dependencies are installed             | Typical use case                                |
|------------------------------------------------------|----------------------------------------------|-------------------------------------------------|
| [Remote build](#remote-build) (recommended)          | Azure (App Service)                          | Default, recommended for most users             |
| [Local build](#local-build)                          | Your machine                                 | Linux/macOS devs, limited Windows scenarios     |
| [Custom dependencies](#custom-dependencies)          | Handled via extra index URL or local install | Non-PyPI dependencies                           |

When deploying your Python function app to Azure, keep these packaging requirements in mind:

- **Package contents, not the folder**: Deploy the contents of your project folder, not the folder itself.
- **Root-level `host.json`**: Ensure a single `host.json` file is at the root of the deployment package, not nested in a subfolder.
- **Exclude development files**: You can exclude folders like `tests/`, `.github/`, and `.venv*/` from the deployed package by including them in `.funcignore`.
- **The build environment must match the production environment**: Your dependencies must be built on an ubuntu machine using the same python version as the production app. [Remote build](#remote-build) handles this scenario automatically.
- **Dependencies must be installed into `./.python_packages/lib/site-packages`**: Remote build installs all dependencies listed in `requirements.txt` into the correct directory.
- **Keep deployment package size in mind**: large dependency sets increase build time, cold start latency, and module import and initialization time. Applications with large scientific or ML libraries (including `pytorch`) are especially impacted.
- **Remote build has a 60-second timeout**: If dependency installation exceeds the limit, the build fails. In that case, consider using a [local build](#local-build) and deploying with prebuilt dependencies.
- **Module import has a 2-minute time limit**: Python module loading and function indexing during startup has a 2-minute limit for Python 3.13 and above, or for older python versions with `PYTHON_ENABLE_INIT_INDEXING` enabled. If your app exceeds this, reduce top-level imports or use lazy imports (import modules inside the function body instead of at the global scope).
