---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_dbt_in_workflows/06_Advanced_Use_dbt_Python_models_in"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dbt transformations in Lakeflow Jobs - (Advanced) Use dbt Python models in a workflow

[← (Advanced) Run dbt with a custom profile](<05_Advanced_Run_dbt_with_a_custom_pro.md>) · [overview ↑](<_index.md>) · section 6/6 of [Use dbt transformations in Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Run dbt Core transformations as a task in a Lakeflow Job to automate, schedule, monitor, and archive your dbt project alongside other workflow tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

dbt support for Python models is in beta and requires dbt 1.3 or greater.

dbt now supports [Python models](https://docs.getdbt.com/docs/building-a-dbt-project/building-models/python-models) on specific data warehouses, including Databricks. With dbt Python models, you can use tools from the Python ecosystem to implement transformations that are difficult to implement with SQL. You can create an Azure Databricks job to run a single task with your dbt Python model, or you can include the dbt task as part of a workflow that includes multiple tasks.

You cannot run Python models in a dbt task using a SQL warehouse. For more information about using dbt Python models with Azure Databricks, see [Specific data warehouses](https://docs.getdbt.com/docs/building-a-dbt-project/building-models/python-models#specific-data-warehouses) in the dbt documentation.

## Errors and troubleshooting

### *Profile file does not exist* error

**Error message**:

```
dbt looked for a profiles.yml file in /tmp/.../profiles.yml but did not find one.
```

**Possible causes**:

The `profiles.yml` file was not found in the specified $PATH. Make sure the root of your dbt project contains the profiles.yml file.
