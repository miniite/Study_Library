---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/dynamic_value_references/01_Use_dynamic_value_references"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic value references - Use dynamic value references

[← overview](<_index.md>) · [Supported value references →](<02_Supported_value_references.md>) · section 1/5 of [Dynamic value references](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use dynamic value references in Lakeflow Jobs to pass job run context, such as the job ID, run ID, start time, parameters, and task state, into a job's tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references](https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use dynamic value references when configuring jobs or tasks. You cannot directly reference dynamic value references from assets configured using tasks like notebooks, queries, or JARs. Dynamic value references must be defined using parameters or fields that pass context into tasks.

Dynamic value references use double curly braces (`{{ }}`). When a job or task runs, a string literal replaces the dynamic value reference. For example, if you configure the following key-value pair as a task parameter:

`{"job_run_id": "job_{{job.run_id}}"}`

If your run ID is `550315892394120`, the value for `job_run_id` evaluates to `job_550315892394120`.

Note

Contents of the double curly braces are not evaluated as expressions. You cannot run operations or functions in double-curly braces.

User-provided value identifiers support alphanumeric and underscore characters. Escape keys that contain special characters by surrounding the identifier with backticks (`` ` ` ``).

Syntax errors, including non-existent dynamic reference values and missing braces, are silently ignored and treated as literal strings. However, if you provide a reference that belongs to a known namespace but is not valid, for example, `{{job.notebook_url}}`, an error message is displayed.

### Use dynamic value references in the jobs UI

Fields that accept dynamic value references provide a shortcut to insert available dynamic value references. Click **{ }** to see this list and insert it into the provided field.

Note

The UI does not auto-complete the keys to reference task values.

Many fields that accept dynamic value references require additional formatting to use them correctly. See [Configure task parameters](<../task_parameters.md>).

### Use dynamic value references in a job JSON

Use `{{ }}` syntax to use dynamic values in job JSON definitions used by the Databricks CLI and REST API.

Job and task parameters have different syntax, and task parameter syntax varies by task type.

The following example shows the partial JSON syntax to configure job parameters using dynamic value references:

```json
{
  "parameters": [
    {
      "name": "my_job_id",
      "default": "{{job.id}}"
    },
    {
      "name": "run_date",
      "default": "{{job.start_time.iso_date}}"
    }
  ]
}
```

The following example shows the partial JSON syntax to configure notebook task parameters using a dynamic value reference:

```json
{
  "notebook_task": {
    "base_parameters": {
      "workspace_id": "workspace_{{workspace.id}}",
      "file_arrival_location": "{{job.trigger.file_arrival.location}}"
    }
  }
}
```

## Review parameters for a job run

After a task completes, you can see resolved parameter values under **Parameters** on the run details page. See [View job run details](<../monitor/_index.md>).
