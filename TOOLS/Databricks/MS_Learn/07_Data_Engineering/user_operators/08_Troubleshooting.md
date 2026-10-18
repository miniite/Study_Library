---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/user_operators/08_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operators in Lakeflow Designer - Troubleshooting

[← Create a complete UC user-defined operator](<07_Create_a_complete_UC_user_defined.md>) · [Additional resources →](<09_Additional_resources.md>) · section 8/9 of [User-defined operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Add user-defined operators to the Lakeflow Designer canvas alongside built-in ones. Build them as python-run-functions or as Unity Catalog UDFs and UDTFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Issue | Solution |
| --- | --- |
| Operator doesn't appear in Lakeflow Designer. | Check that `.user_defined_operators.yaml` exists and lists your function or file path. For `python-run-function` operators, verify the file path and that the YAML file is accessible. |
| Schema validation fails. | Verify your YAML against the official schema at `https://your-workspace.cloud.databricks.com/static/schemas/user-defined-operator-v0.1.0.json`. |
| Permission denied. | For UC-based operators, verify users have `EXECUTE` on the function and `USE SCHEMA` on the schema. For `python-run-function` operators, verify users have read access to the YAML file. |
| `python-run-function` operator fails at runtime. | Check that the `run()` function signature matches `def run(config, inputs, spark)`. Verify that port names in the code match the YAML and that the return dictionary keys match output port `name` values. |
| UDTF returns wrong types. | UDTF return types must be explicit; you can't reference input column types. |

## Permissions

| Permission | Purpose |
| --- | --- |
| **Read access** to `.user_defined_operators.yaml`. | Discover the operator. |
| **Read access** to the YAML file (`python-run-function` only). | Load the operator definition. |
| **EXECUTE** on the Unity Catalog function (UC-based operators only). | Run the operator. |
| **USE SCHEMA** on the schema (UC-based operators only). | Access the schema where the function is created. |
| Other permissions | Depending on your operator, users may require other permissions. For example, `USE CONNECTION` on a Unity Catalog connection for HTTP API calls. |
