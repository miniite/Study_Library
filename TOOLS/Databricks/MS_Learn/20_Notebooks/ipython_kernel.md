---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/ipython_kernel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/ipython-kernel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# IPython kernel in Databricks notebooks

**Learn page** · `reference-architecture` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/ipython-kernel)

<!-- explainer:start -->
> **From Microsoft Learn** - The IPython kernel executes Python code in Azure Databricks notebooks (Databricks Runtime 11.3 LTS and above), adding Jupyter display tooling and interactive debugging.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/ipython-kernel](https://learn.microsoft.com/en-us/azure/databricks/notebooks/ipython-kernel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [IPython kernel](https://ipython.readthedocs.io/en/stable/index.html#ipython-documentation) is a Jupyter kernel for Python code execution. Jupyter, and other compatible notebooks, use the IPython kernel for executing Python notebook code.

In Databricks Runtime 11.3 LTS and above, Python notebooks use the IPython kernel to execute Python code.

In Databricks Runtime 11.3 LTS and above, you can pass input to ipykernel in Python notebooks. This allows you to use interactive tools such as the Python debugger in the notebook. For an example notebook that illustrates how to use the Python debugger, see [Debug in Python notebooks](<../23_Developers/python/_index.md>).

## Benefits of using the IPython kernel

With the IPython kernel, Azure Databricks can add better support for open source tools built for Jupyter notebooks. Using the IPython kernel on Azure Databricks adds support for IPython's display and output tooling. See [IPython.core.display](https://IPython.readthedocs.io/en/stable/api/generated/IPython.display.html) for more information. Also, the IPython kernel captures the stdout and stderr outputs of child processes created by a notebook, allowing that output to be included in the notebook's command results.

## Known issue

The IPython command `update_display` only updates the outputs of the current cell.
