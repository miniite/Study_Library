---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/model_update_triggers/02_Add_a_model_update_trigger"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when models are updated - Add a model update trigger

[← How model update triggers work](<01_How_model_update_triggers_work.md>) · [Job parameters associated with model update triggers →](<03_Job_parameters_associated_with_mod.md>) · section 2/5 of [Trigger jobs when models are updated](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Trigger a Lakeflow Job when a Unity Catalog model is created, a model version is ready, or a model alias is set, without cron schedules or always-on clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add a model update trigger to an existing job:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. In the list of jobs, click the name of the job to which you want to add a trigger.
3. In the **Job details** pane on the right, click **Add trigger**.
4. In **Trigger type**, select **Model update**.
5. Under **Scope**, select **Model**, **Schema**, or **Metastore**, and then specify the model or schema to monitor.
6. Under **Condition**, select the event to trigger on:
   - **Model is created**
   - **Model version is ready**
   - **Model alias is set**. Specify up to 10 aliases to monitor. The trigger responds when any of the specified aliases is set.
7. (Optional) Configure advanced options:
   - **Minimum time between triggers in seconds**: The minimum time to wait to trigger a run after a previous run. Models updated during this period trigger a run only after the waiting time expires. Use this setting to control the frequency of run creation.
   - **Wait after last change in seconds**: The time to wait to trigger a run after a model update. Another model update during this period resets the timer. This setting can be used when model updates come in batches, and the whole batch needs to be processed after all updates have arrived.
8. To validate the configuration, click **Test trigger**. If there are no errors, the button shows **Success**.
9. Click **Save**.

After you save the trigger, wait approximately one minute for the trigger to initialize. The message **The trigger will be evaluated soon** indicates that initialization is in progress. After initialization, any matching model event in the scope triggers a job run.

To edit, pause, or remove this trigger later, use the **Schedules & Triggers** section of the **Job details** pane. See [Manage existing triggers](<../triggers.md#manage>).

Note

You can also configure model update triggers from the [Jobs API](https://docs.databricks.com/api/workspace/jobs). See [Configure a model update trigger with the Jobs API](#jobs-api).

### Example: Validate models on new versions or aliases

To run a validation, testing, or promotion job when a model changes, configure a trigger with the **Model** scope and either the **Model version is ready** or **Model alias is set** condition. For alias changes, specify the aliases to monitor, such as `prod` and `staging`. To monitor several models at once, use the **Schema** scope instead. After the trigger initializes, a matching change to a monitored model triggers a job run.

### Example: Audit models across a schema or metastore

To audit every model created in a schema or metastore, configure a trigger with the **Schema** or **Metastore** scope and the **Model is created** condition. After the trigger initializes, any model created in the scope triggers a job run that can record or validate the change.
