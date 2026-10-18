---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/user_operators/01_Create_a_local_user_defined_operat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operators in Lakeflow Designer - Create a local user-defined operator with Genie Code

[← overview](<_index.md>) · [Operator logic →](<02_Operator_logic.md>) · section 1/9 of [User-defined operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Add user-defined operators to the Lakeflow Designer canvas alongside built-in ones. Build them as python-run-functions or as Unity Catalog UDFs and UDTFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When Genie Code is available in your workspace, you can create a local user-defined operator from the Lakeflow Designer canvas:

1. In the **Operators** menu, select **Create user-defined operator**.
2. Enter a description and, optionally, a name. Select **Generate preview**.
3. Review the generated configuration and Python function, then select **Approve and create**.

Designer stores the local operator's definition in the current file and adds it to the **Operators** menu. Use the operator's actions menu to edit or delete the definition. You must remove every instance of the operator from the canvas before you can delete its definition.

## How user-defined operators work

A shared user-defined operator consists of:

- **Operator logic**: The code that runs when the operator executes. This can be an inline Python `run()` function (for `python-run-function`) or a Unity Catalog function (for `uc-udf` and `uc-udtf`).
- **YAML configuration**: Tells Lakeflow Designer how to present the operator in the UI, including the operator's name, description, input parameters, UI widgets, and ports. All operator types use the `user-defined-operator-v0.1.0` schema.
- **Registration file**: An entry in `.user_defined_operators.yaml` that lets Lakeflow Designer discover the operator.
