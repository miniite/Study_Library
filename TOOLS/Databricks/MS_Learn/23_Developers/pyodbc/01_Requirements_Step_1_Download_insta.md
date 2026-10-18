---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pyodbc/01_Requirements_Step_1_Download_insta"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Python and pyodbc to Azure Databricks - Requirements + Step 1: Download, install, and configure software

[← overview](<_index.md>) · [Step 2: Test your configuration →](<02_Step_2_Test_your_configuration.md>) · section 1/4 of [Connect Python and pyodbc to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to connect to data in Azure Databricks from your local Python code by using the pyodbc open source module.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A local development machine running one of the following:
  - macOS
  - Windows
  - A Unix or Linux distribution that supports `.rpm` or `.deb` files
- [pip](https://pip.pypa.io/en/stable/installing/).
- For Unix, Linux, or macOS, [Homebrew](https://brew.sh/).
- An Azure Databricks cluster, a Databricks SQL warehouse, or both. For more information, see [Compute configuration reference](<../../18_Compute/configure/_index.md>) and [Connect to a SQL warehouse](<../../18_Compute/sql_warehouse.md>).

In this step, you download and install the Databricks ODBC driver, the `unixodbc` package, and the `pyodbc` module. (The `pyodbc` module requires the `unixodbc` package on Unix, Linux, and macOS.) You also configure an ODBC Data Source Name (DSN) to authenticate with and connect to your cluster or SQL warehouse.

1. [Download and install the Databricks ODBC driver](<../download.md>) and [and configure an ODBC DSN](<../dsn.md>) for your operating system.
2. For Unix, Linux, and macOS, install the `unixodbc` package: from the terminal, use Homebrew to run the command `brew install unixodbc`. For more information, see [unixodbc](https://formulae.brew.sh/formula/unixodbc) on the Homebrew website.
3. Install the `pyodbc` module: from the terminal or command prompt, use `pip` to run the command `pip install pyodbc`. For more information, see [pyodbc](https://pypi.org/project/pyodbc/) on the PyPI website and [Install](https://github.com/mkleehammer/pyodbc/wiki/Install) in the pyodbc Wiki.
