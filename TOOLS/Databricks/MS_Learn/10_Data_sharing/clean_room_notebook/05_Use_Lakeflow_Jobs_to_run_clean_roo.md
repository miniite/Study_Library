---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/clean_room_notebook/05_Use_Lakeflow_Jobs_to_run_clean_roo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run notebooks in clean rooms - Use Lakeflow Jobs to run clean room notebooks

[← Run a notebook in a clean room](<04_Run_a_notebook_in_a_clean_room.md>) · [overview ↑](<_index.md>) · section 5/5 of [Run notebooks in clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to run notebooks in a clean room. Clean Rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can build complex, recurring workflows around your clean room assets using Azure Databricks workflows. For example, you can create a recurring workflow that runs a clean room notebook task, then runs a task that immediately updates a report based on the clean room's output.

The following features facilitate complex clean room workflows:

- **Clean Room notebook task type**: Directly select and run a clean room notebook as a dedicated workflows task. See [Run notebooks in clean rooms](<_index.md>).
- **Azure Databricks Supplied output values**: All clean room notebooks tasks make the `{{tasks.<your_task_name>.output.catalog_name}}` and `{{tasks.<your_task_name>.output.schema_name}}` dynamic value references available to all downstream tasks. These values can be used for setting up workflows where a task is automatically passed the path to an upstream clean room notebook tasks's output schema. See [Supported value references](<../../07_Data_Engineering/dynamic_value_references/02_Supported_value_references.md#supported-value-references>)
  - `output.catalog_name` is automatically populated with the clean room's output catalog name.
  - `output.schema_name` is automatically populated with the clean room notebook task's dynamically-generated output schema name.
- **Lakeflow Jobs**: Use **Task values** that pass job parameter values to clean room notebooks or capture clean room notebook output and pass that output to other workflow tasks. See [Task values](<../../07_Data_Engineering/task_values.md>) to pass information between tasks.
- **Task values:** Like regular notebook tasks, clean room notebook tasks can set **Task values** that are passed to downstream workflow tasks. Use the syntax: `dbutils.jobs.taskValues.set(key="key", value="value")`. See more about [Task values](<../../07_Data_Engineering/task_values.md>).
