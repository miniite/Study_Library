---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/user_operators"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operators in Lakeflow Designer

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators)

<!-- explainer:start -->
> **From Microsoft Learn** - Add user-defined operators to the Lakeflow Designer canvas alongside built-in ones. Build them as python-run-functions or as Unity Catalog UDFs and UDTFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow Designer lets you create *user-defined operators* that appear directly in the canvas alongside built-in operators. Use them to extend Lakeflow Designer with your own business logic, calculations, or integrations.

You can create a local user-defined operator with Genie Code for the current file, or register a shared user-defined operator for use across files.

Shared user-defined operators have three types:

- **`python-run-function`**: A standalone YAML file with inline Python stored in the workspace. Best for DataFrame-level transformations and external integrations. Permissions are managed at the workspace file level.
- **`uc-udf`**: Wraps a Unity Catalog scalar function. Best for column-level transformations. Access is governed by Unity Catalog permissions.
- **`uc-udtf`**: Wraps a Unity Catalog table-valued function. Best for table-level transforms like ML clustering and aggregation. Access is governed by Unity Catalog permissions.

| Feature | `python-run-function` | `uc-udf` | `uc-udtf` |
| --- | --- | --- | --- |
| Example use case | DataFrame transforms, API integrations, email notifications | Column-level calculations (BMI, interest rates) | ML clustering, aggregation across rows |
| Input | DataFrames | Single values | Entire table, row by row |
| Output | DataFrames | Single value | Table (multiple rows) |
| Requires Unity Catalog function | No | Yes | Yes |
| Access governance | Workspace file permissions | Unity Catalog permissions (`EXECUTE`, `USE SCHEMA`) | Unity Catalog permissions (`EXECUTE`, `USE SCHEMA`) |
| Supported languages | Python only | SQL or Python in a SQL wrapper | SQL or Python in a SQL wrapper |

## Sections (read in order)

1. [Create a local user-defined operator with Genie Code](<01_Create_a_local_user_defined_operat.md>)
2. [Operator logic](<02_Operator_logic.md>)
3. [YAML configuration](<03_YAML_configuration.md>)
4. [Register and deploy your operator to Lakeflow Designer](<04_Register_and_deploy_your_operator.md>)
5. [Advanced configurations](<05_Advanced_configurations.md>)
6. [Create a complete python-run-function user-defined operator](<06_Create_a_complete_python_run_funct.md>)
7. [Create a complete UC user-defined operator](<07_Create_a_complete_UC_user_defined.md>)
8. [Troubleshooting](<08_Troubleshooting.md>)
9. [Additional resources](<09_Additional_resources.md>)
