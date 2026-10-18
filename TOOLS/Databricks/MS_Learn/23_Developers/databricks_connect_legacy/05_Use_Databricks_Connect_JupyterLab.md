---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/05_Use_Databricks_Connect_JupyterLab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Use Databricks Connect - JupyterLab

[← Use Databricks Connect - In this section:](<04_Use_Databricks_Connect_In_this_sec.md>) · [Use Databricks Connect - Classic Jupyter Notebook →](<06_Use_Databricks_Connect_Classic_Jup.md>) · section 5/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Before you begin to use Databricks Connect, you must [meet the requirements](#requirements-legacy) and [set up the client](#set-up-legacy) for Databricks Connect.

To use Databricks Connect with [JupyterLab](https://jupyterlab.readthedocs.io/en/stable/) and Python, follow these instructions.

1. To install JupyterLab, with your Python virtual environment activated, run the following command from your terminal or Command Prompt:

   ```bash
   pip3 install jupyterlab
   ```
2. To start JupyterLab in your web browser, run the following command from your activated Python virtual environment:

   ```bash
   jupyter lab
   ```

   If JupyterLab does not appear in your web browser, copy the URL that starts with `localhost` or `127.0.0.1` from your virtual environment, and enter it in your web browser's address bar.
3. Create a new notebook: in JupyterLab, click **File > New > Notebook** on the main menu, select **Python 3 (ipykernel)** and click **Select**.
4. In the notebook's first cell, enter either the [example code](#example-code-legacy) or your own code. If you use your own code, at minimum you must instantiate an instance of `SparkSession.builder.getOrCreate()`, as shown in the [example code](#example-code-legacy).
5. To run the notebook, click **Run > Run All Cells**.
6. To debug the notebook, click the bug (**Enable Debugger**) icon next to **Python 3 (ipykernel)** in the notebook's toolbar. Set one or more breakpoints, and then click **Run > Run All Cells**.
7. To shut down JupyterLab, click **File > Shut Down**. If the JupyterLab process is still running in your terminal or Command Prompt, stop this process by pressing `Ctrl + c` and then entering `y` to confirm.

For more specific debug instructions, see [Debugger](https://jupyterlab.readthedocs.io/en/stable/user/debugger.html).
