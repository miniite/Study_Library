---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/run_notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/run-notebook"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/run-notebook)

<!-- explainer:start -->
> **From Microsoft Learn** - Run Databricks notebooks interactively or as a scheduled job, control which cells run, and configure notifications and Databricks Advisor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/run-notebook](https://learn.microsoft.com/en-us/azure/databricks/notebooks/run-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can run a Databricks notebook interactively, one cell or many at a time, or schedule it to run automatically as a job. Before you can run any cell, you must [attach the notebook to a cluster](<notebook_compute.md#attach>).

To run all the cells in a notebook, select **Run All** in the notebook toolbar.

Important

Do not use **Run All** if steps for [mount and unmount](<../06_Data_guides/mounts.md>) are in the same notebook. It could lead to a race condition and possibly corrupt the mount points.

To run a single cell, click in the cell and press **shift+enter**. You can also run a subset of lines in a cell or a subset of cells. See [Run selected text](<basic_editing/05_Cell_actions.md#run-selected-text>) and [Run selected cells](<basic_editing/05_Cell_actions.md#run-selected-cells>).

To run all cells before or after a cell, use the cell run menu and select **Run All Above** or **Run All Below**. **Run All Below** includes the cell you are in; **Run All Above** does not.

![Cell run options](<../_media/cell_run_new_0ecdee_38a70c.png>)

The behavior of **Run All Above** and **Run All Below** depends on the cluster that the notebook is attached to.

- On a cluster running Databricks Runtime 13.3 LTS or below, cells are executed individually. If an error occurs in a cell, the execution continues with subsequent cells.
- On a cluster running Databricks Runtime 14.0 or above, or on a SQL warehouse, cells are executed as a batch. Any error halts execution, and you cannot cancel the execution of individual cells. You can use the **Interrupt** button to stop execution of all cells.

To skip a cell when running multiple cells (**Run All**, **Run All Above**, or **Run All Below**), use the `%skip` magic command at the beginning of the cell you want to skip.

When a notebook is running, the icon in the notebook tab changes from ![notebook tab icon](<../_media/nb_not_running_icon_d126da_3dd0ca.png>) to ![running notebook tab icon](<../_media/nb_running_icon_5b0144_8e4c83.png>). If notifications are enabled in your browser and you navigate to a different tab while a notebook is running, a notification appears when the notebook finishes.

To stop or interrupt a running notebook, select ![the interrupt button](<../_media/nb_interrupt_button_3def96_cf1c9b.png>) in the notebook toolbar. You can also select **Run > Interrupt execution**, or use the keyboard shortcut `I I`.

## Schedule a notebook run

To automatically run a notebook on a regular schedule, [create a notebook job](<schedule_notebook_jobs.md>).

## Run Lakeflow pipelines from a notebook

For information about starting a Lakeflow pipeline run from a notebook, see [Develop and debug pipelines with a notebook (legacy)](<../07_Data_Engineering/notebook_devex.md>).

## Notifications

Notifications alert you to certain events, such as which command is currently running and which commands are in error state. When your notebook shows multiple error notifications, the first one includes a link that allows you to clear all notifications. Notebook notifications are enabled by default. You can disable them in [user settings](<notebooks_manage.md#configure-notebook-settings>).

### Background notifications

If you start a notebook run and then navigate away from the tab or window that the notebook is running in, a notification appears when the notebook is completed. You can disable this notification in your browser settings.

### Databricks Advisor

Databricks Advisor automatically analyzes commands every time they are run and displays appropriate advice in the notebooks. The advice notices provide information that can assist you in improving the performance of workloads, reducing costs, and avoiding common mistakes.

#### View advice

A blue box with a lightbulb icon signals that advice is available for a command. The box displays the number of distinct pieces of advice.

![Databricks advice](<../_media/advice_collapsed_73cbab_d65161.png>)

Click the lightbulb to expand the box and view the advice. One or more pieces of advice become visible.

![View advice](<../_media/advice_expanded_7ef102_9b2c92.png>)

Click the **Learn more** link to view documentation providing more information related to the advice.

Click the **Don't show me this again** link to hide the piece of advice. This type of advice no longer appears. This action can be [reversed in Editor settings](#advice-settings).

Click the lightbulb again to collapse the advice box.

### Advice settings

To turn on or turn off Databricks Advisor, go to [user settings](<notebooks_manage.md#configure-notebook-settings>) or click the gear icon in the expanded advice box.

Use the **Turn on Databricks Advisor** option to turn on or turn off advice.

The **Reset hidden advice** link is displayed if one or more types of advice is currently hidden. Click the link to make that advice type visible again.
