---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/user_operators/04_Register_and_deploy_your_operator"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operators in Lakeflow Designer - Register and deploy your operator to Lakeflow Designer

[← YAML configuration](<03_YAML_configuration.md>) · [Advanced configurations →](<05_Advanced_configurations.md>) · section 4/9 of [User-defined operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Add user-defined operators to the Lakeflow Designer canvas alongside built-in ones. Build them as python-run-functions or as Unity Catalog UDFs and UDTFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For your operator to appear in Lakeflow Designer, register it in a `.user_defined_operators.yaml` file:

- **Workspace level:** Place the file in the root of your workspace to make the operator visible to all users.
- **User level:** Place the file in your user home folder (`/Workspace/Users/<user-name>/.user_defined_operators.yaml`) to make operators visible only to you.

The `operators:` section supports file paths, Unity Catalog function references, and glob patterns. You can mix entry types:

```yaml
operators:
  # File path (python-run-function operators)
  - /Workspace/Users/me/udos/my_operator.yaml
  # Glob pattern (registers all matching files)
  - /Workspace/Users/me/udos/transforms/*.yaml
  # UC function reference (uc-udf and uc-udtf operators)
  - catalog: my_catalog
    schema: my_schema
    functionName: my_function
```

## Update or remove an operator

When you change an operator's code, refresh your user-defined operators to load the change. In the **Operators** tab of the menu, click ![Refresh icon.](<../../_media/refreshicon_5cd452_286656.svg>).

- If the operator keeps the same `version`, refreshing loads the updated code.
- If the operator has a new `version`, the operator on the canvas prompts you to upgrade to it (or keep the current version) after you refresh.

To remove an operator from Lakeflow Designer, delete its entry from `.user_defined_operators.yaml`. For `uc-udf` and `uc-udtf` operators, you can also drop the underlying Unity Catalog function with `DROP FUNCTION` if you no longer need it.
