---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_sql_cli/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL CLI - Requirements

[← overview](<_index.md>) · [Install the Databricks SQL CLI →](<02_Install_the_Databricks_SQL_CLI.md>) · section 1/4 of [Databricks SQL CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Demonstrates how to use the Databricks SQL command line interface (Databricks SQL CLI) to run SQL queries on Databricks SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- At least one Databricks SQL [warehouse](<../../18_Compute/sql_warehouse.md>). [Create a warehouse](<../../18_Compute/create/_index.md>), if you do not already have one.
- [Python](https://www.python.org/) 3.7 or higher. To check whether you have Python installed, run the command `python --version` from your terminal or Command Prompt. (On some systems, you may need to enter `python3` instead.) [Install Python](https://www.python.org/downloads/), if you do not have it already installed.
- [pip](https://pip.pypa.io/), the package installer for Python. Newer versions of Python install `pip` by default. To check whether you have `pip` installed, run the command `pip --version` from your terminal or Command Prompt. (On some systems, you may need to enter `pip3` instead.) [Install pip](https://pip.pypa.io/en/stable/installation/), if you do not have it already installed.
- (Optional) A utility for creating and managing Python [virtual environments](https://packaging.python.org/en/latest/tutorials/installing-packages/#creating-and-using-virtual-environments), such as [venv](https://packaging.python.org/en/latest/key_projects/#pipenv). Virtual environments help to ensure that you are using the correct versions of Python and the Databricks SQL CLI together. Setting up and using virtual environments is outside of the scope of this article. For more information, see [Creating Virtual Environments](https://packaging.python.org/en/latest/tutorials/installing-packages/#creating-and-using-virtual-environments).
