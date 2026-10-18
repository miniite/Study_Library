---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utils/05_Jobs_utility_dbutils_jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities ( dbutils ) reference - Jobs utility (dbutils.jobs)

[← File system utility (dbutils.fs)](<04_File_system_utility_dbutils_fs.md>) · [Notebook utility (dbutils.notebook) →](<06_Notebook_utility_dbutils_notebook.md>) · section 5/9 of [Databricks Utilities ( dbutils ) reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Understand and learn how to use Databricks Utilities to work with files, object storage, and secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-utils); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The jobs utility module contains jobs features commands.

Note

This utility is available only for Python.

The following table lists the available modules for this utility, which you can retrieve using `dbutils.jobs.help()`.

| Submodule | Description |
| --- | --- |
| [taskValues](#dbutils-jobs-taskvalues) | Provides utilities for leveraging job task values |

### taskValues subutility (dbutils.jobs.taskValues)

Note

This subutility is available only for Python.

Provides commands for leveraging job task values.

Use this sub-utility to set and get arbitrary values during a job run. These values are called *task values*. Any task can get values set by upstream tasks and set values for downstream tasks to use.

Each task value has a unique key within the same task. This unique key is known as the task value's key. A task value is accessed with the task name and the task value's key. You can use this to pass information downstream from task to task within the same job run. For example, you can pass identifiers or metrics, such as information about the evaluation of a machine learning model, between different tasks within a job run.

The following table lists available commands for this subutility, which you can retrieve using `dbutils.jobs.taskValues.help()`.

| Command | Description |
| --- | --- |
| [get](#dbutils-jobs-taskvalues-get) | Gets the contents of the specified task value for the specified task in the current job run. |
| [set](#dbutils-jobs-taskvalues-set) | Sets or updates a task value. You can set up to 250 task values for a job run. |

#### get command (dbutils.jobs.taskValues.get)

Note

This command is available only for Python.

On Databricks Runtime 10.4 and earlier, if `get` cannot find the task, a [Py4JJavaError](https://www.py4j.org/py4j_java_protocol.html#py4jjavaerror) is raised instead of a `ValueError`.

`get(taskKey: String, key: String, default: int, debugValue: int): Seq`

Gets the contents of the specified task value for the specified task in the current job run.

When the specified task ran inside a `For each` task, `get` returns a list with one element per iteration, ordered by iteration index, instead of a single value. See [Read values from a `For each` task's iterations](<../../07_Data_Engineering/task_values.md#for-each-outputs>).

To display complete help for this command, run:

```
dbutils.jobs.taskValues.help("get")
```

#### Example

For example:

```python
dbutils.jobs.taskValues.get(taskKey    = "my-task", \
                            key        = "my-key", \
                            default    = 7, \
                            debugValue = 42)
```

In the preceding example:

- `taskKey` is the name of the task that sets the task value. If the command cannot find this task, a `ValueError` is raised.
- `key` is the name of the task value's key that you set with the [set command (dbutils.jobs.taskValues.set)](#dbutils-jobs-taskvalues-set). If the command cannot find this task value's key, a `ValueError` is raised (unless `default` is specified).
- `default` is an optional value that is returned if `key` cannot be found. `default` cannot be `None`.
- `debugValue` is an optional value that is returned if you try to get the task value from within a notebook that is running outside of a job. This can be useful during debugging when you want to run your notebook manually and return some value instead of raising a `TypeError` by default. `debugValue` cannot be `None`.

If you try to get a task value from within a notebook that is running outside of a job, this command raises a `TypeError` by default. However, if the `debugValue` argument is specified in the command, the value of `debugValue` is returned instead of raising a `TypeError`.

#### set command (dbutils.jobs.taskValues.set)

Note

This command is available only for Python.

`set(key: String, value: String): boolean`

Sets or updates a task value. You can set up to 250 task values for a job run.

To display complete help for this command, run:

```
dbutils.jobs.taskValues.help("set")
```

#### Example

Some examples include:

```python
dbutils.jobs.taskValues.set(key   = "my-key", \
                            value = 5)

dbutils.jobs.taskValues.set(key   = "my-other-key", \
                            value = "my other value")
```

In the preceding examples:

- `key` is the task value's key. This key must be unique to the task. That is, if two different tasks each set a task value with key `K`, these are two different task values that have the same key `K`.
- `value` is the value for this task value's key. This command must be able to represent the value internally in JSON format. The size of the JSON representation of the value cannot exceed 48 KiB.

If you try to set a task value from within a notebook that is running outside of a job, this command does nothing.

## Library utility (dbutils.library)

Most methods in the `dbutils.library` module are deprecated. See [Library utility (dbutils.library) (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/dev-tools/dbutils-library).

You might need to programmatically restart the Python process on Azure Databricks to ensure that locally installed or upgraded libraries function correctly in the Python kernel for your current SparkSession. To do this, run the `dbutils.library.restartPython` command. See [Restart the Python process on Azure Databricks](<../../18_Compute/restart_python_process.md>).
