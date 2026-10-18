---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/develop_python_worker_extensions/03_Publish_your_extension"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/develop-python-worker-extensions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Python worker extensions for Azure Functions - Publish your extension

[← Consume your extension locally](<02_Consume_your_extension_locally.md>) · [overview ↑](<_index.md>) · section 3/3 of [Develop Python worker extensions for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to create and publish worker extensions that let you inject middleware behavior into Python functions running in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/develop-python-worker-extensions](https://learn.microsoft.com/en-us/azure/azure-functions/develop-python-worker-extensions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you've created and verified your extension, you still need to complete these remaining publishing tasks:

> [!div class="checklist"]
> + Choose a license.
> + Create a readme.md and other documentation. 
> + Publish the extension library to a Python package registry or a version control system (VCS).

**PyPI**

To publish your extension to PyPI:

1. Run the following command to install `twine` and `wheel` in your default Python environment or a virtual environment:

    ```bash
    pip install twine wheel
    ```

1. Remove the old `dist/` folder from your extension repository.

1. Run the following command to generate a new package inside `dist/`:

    ```bash
    python setup.py sdist bdist_wheel
    ```

1. Run the following command to upload the package to PyPI:

    ```bash
    twine upload dist/*
    ```

    You may need to provide your PyPI account credentials during upload. You can also test your package upload with `twine upload -r testpypi dist/*`. For more information, see the [Twine documentation](https://twine.readthedocs.io/en/stable/).

After these steps, customers can use your extension by including your package name in their requirements.txt.

For more information, see the [official Python packaging tutorial](https://packaging.python.org/tutorials/packaging-projects/).

**GitHub**

You can also publish the extension source code with the setup.py file to a GitHub repository, as shown in [this sample repository](https://github.com/Azure-Samples/python-worker-extension-timer). 

For more information about VCS support in pip, see the [official pip VCS support documentation](https://pip.pypa.io/en/stable/cli/pip_install/#vcs-support).

---

## Examples

+ You can view completed sample extension project from this article in the [python_worker_extension_timer](https://github.com/Azure-Samples/python-worker-extension-timer) sample repository. 

+ OpenCensus integration is an open-source project that uses the extension interface to integrate telemetry tracing in Azure Functions Python apps. See the [opencensus-python-extensions-azure](https://github.com/census-ecosystem/opencensus-python-extensions-azure/tree/main/extensions/functions) repository to review the implementation of this Python worker extension.

## Next steps

For more information about Azure Functions Python development, see the following resources:

* [Azure Functions Python developer guide](<../functions_reference_python/_index.md>)
* [Best practices for Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/functions_best_practices/_index.md>)
* [Azure Functions developer reference](<../functions_reference/_index.md>)
