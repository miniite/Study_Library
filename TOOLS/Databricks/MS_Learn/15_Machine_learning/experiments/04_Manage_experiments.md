---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/experiments/04_Manage_experiments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Organize training runs with MLflow experiments - Manage experiments

[← View experiments](<03_View_experiments.md>) · [overview ↑](<_index.md>) · section 4/4 of [Organize training runs with MLflow experiments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to create and manage MLflow experiments to organize agent traces, LLM application evaluations, and ML model training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments](https://learn.microsoft.com/en-us/azure/databricks/mlflow/experiments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can rename, delete, or manage permissions for an experiment you own from the experiments page, the [experiment details page](#experiment-page), or the workspace menu.

Note

You cannot directly rename, delete, or manage permissions on an MLflow experiment that was created by a notebook in a Databricks Git folder. You must perform these actions at the Git folder level.

### Rename experiment

You can rename an experiment that you own from the [**Experiments** page](#experiment-page) or from the experiment details page for that experiment.

- On the **Experiments** page, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) in the rightmost column and then click **Rename**.

![Rename from the Experiments page.](<../../_media/expts_page_change_permission_22a3f8_2b373a.png>)

- On the experiment details page, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) next to **Permissions** and then click **Rename**.

![Rename from the experiment details page.](<../../_media/expt_page_kebab_ca23d8_c8b2e1.png>)

You can rename a workspace experiment from the workspace. Right-click the experiment name and then click **Rename**.

### Get experiment ID and path to experiment

On the experiment details page, you can get the path to a notebook experiment by clicking the information icon ![information icon](<../../_media/info_icon_6e8da7_3c5e9a.png>) to the right of the experiment name. A pop-up note appears that shows the path to the experiment, the experiment ID, and the artifact location. You can use the experiment ID in the MLflow command `set_experiment` to set the active MLflow experiment.

![Experiment name icon](<../../_media/get_experiment_path_57eeb3_3bfe38.png>)

From a notebook, you can copy the full path of the experiment by clicking ![Path icon.](<../../_media/path_icon_42c882_47c1ac.png>) in the notebook's experiment sidebar.

![Experiment path icon in notebook sidebar.](<../../_media/get_experiment_name_b84529_7c8c22.png>)

### Delete notebook experiment

Notebook experiments are part of the notebook and cannot be deleted separately. When you [delete a notebook](<../../20_Notebooks/notebooks_manage.md#delete-a-notebook>), the associated notebook experiment is deleted. When you delete a notebook experiment using the UI, the notebook is also deleted.

To delete notebook experiments using the API, use the [Workspace API](https://docs.databricks.com/api/workspace/introduction) to ensure both the notebook and experiment are deleted from the workspace.

### Delete a workspace or notebook experiment

You can delete an experiment that you own from the [experiments page](#experiment-page) or from the experiment details page.

Important

When you delete a notebook experiment, the notebook is also deleted.

- On the **Experiments** page, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) in the rightmost column and then click **Delete**.

![Delete from experiments page.](<../../_media/expts_page_change_permission_22a3f8_2b373a.png>)

- On the experiment details page, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) next to **Permissions** and then click **Delete**.

![Delete from experiment details page.](<../../_media/expt_page_kebab_ca23d8_c8b2e1.png>)

You can delete a workspace experiment from the workspace. Right-click the experiment name and then click **Move to Trash**.

### Change permissions for an experiment

To change permissions for an experiment from the [experiment details page](#experiment-page), click **Permissions**.

![Experiment details page permissions menu](<../../_media/expt_permission_bb47a5_0f8b69.png>)

You can change permissions for an experiment that you own from the [**Experiments** page](#experiment-page). Click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) in the rightmost column and then click **Permissions**.

![Change permissions from the Experiments page.](<../../_media/expts_page_change_permission_22a3f8_2b373a.png>)

For information on experiment permission levels, see [MLflow experiment ACLs](<../../26_Security_compliance/access_control/_index.md>).

## Copy experiments between workspaces

To migrate MLflow experiments between workspaces, you can use the community-driven open source project [MLflow Export-Import](https://github.com/mlflow/mlflow-export-import#why-use-mlflow-export-import).

With these tools, you can:

- Share and collaborate with other data scientists in the same or another tracking server. For example, you can clone an experiment from another user into your workspace.
- Copy MLflow experiments and runs from your local tracking server to your Databricks workspace.
- Back up mission critical experiments and models to another Databricks workspace.
