---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_sql_cli/02_Install_the_Databricks_SQL_CLI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL CLI - Install the Databricks SQL CLI

[← Requirements](<01_Requirements.md>) · [Authentication →](<03_Authentication.md>) · section 2/4 of [Databricks SQL CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Demonstrates how to use the Databricks SQL command line interface (Databricks SQL CLI) to run SQL queries on Databricks SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you meet the [requirements](#requirements), install the [Databricks SQL CLI](https://pypi.org/project/databricks-sql-cli) package from the Python Packaging Index (PyPI). You can use `pip` to install the Databricks SQL CLI package from PyPI by running `pip` with one of the following commands.

```bash
pip install databricks-sql-cli

# Or...

python -m pip install databricks-sql-cli
```

To upgrade a previously installed version of the Databricks SQL CLI, run `pip` with one of the following commands.

```bash
pip install databricks-sql-cli --upgrade

# Or...

python -m pip install databricks-sql-cli --upgrade
```

To check your installed version of the Databricks SQL CLI run `pip` with one of the following commands.

```bash
pip show databricks-sql-cli

# Or...

python -m pip show databricks-sql-cli
```
