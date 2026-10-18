---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_f37fab/07_Access_bundle_variables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration in Python - Access bundle variables

[← Create resources using metadata](<06_Create_resources_using_metadata.md>) · [Modify resources defined in YAML or Python →](<08_Modify_resources_defined_in_YAML_o.md>) · section 7/8 of [Bundle configuration in Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to work with Python support for Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Bundle substitutions and custom variables enable dynamic retrieval of values so that settings can be determined at the time a bundle is deployed and run on a target. For information about bundle variables, see [Custom variables](<../variables/02_Custom_variables.md#custom-variables>).

In Python, define variables, then use the `bundle` parameter to access them. See [`@variables` decorator](https://databricks.github.io/cli/python/databricks.bundles.core.html#decorators), [Variable](https://databricks.github.io/cli/python/databricks.bundles.core.html#databricks.bundles.core.Variable), [Bundle](https://databricks.github.io/cli/python/databricks.bundles.core.html#databricks.bundles.core.Bundle), and [Resources](https://databricks.github.io/cli/python/databricks.bundles.core.html#databricks.bundles.core.Resources).

```python
from databricks.bundles.core import Bundle, Resources, Variable, variables

@variables
class Variables:
    # Define a variable
    warehouse_id: Variable[str]

def load_resources(bundle: Bundle) -> Resources:
    # Resolve the variable
    warehouse_id = bundle.resolve_variable(Variables.warehouse_id)

    ...
```

Variables can also be accessed in Python using [substitutions](<../variables/01_Substitutions.md#substitutions>).

```python
sample_job = Job.from_dict(
    {
        "name": "sample_job",
        "tasks": [
            {
                "task_key": "my_sql_query_task",
                "sql_task": {
                    "warehouse_id": "${var.warehouse_id}",
                    "query": {
                        "query_id": "11111111-1111-1111-1111-111111111111",
                    },
    ...
```

Use [target overrides](<../reference_7081ff/12_targets.md#targets>) to set variable values for different deployment targets.
