---
id: "TOOLS/Databricks/MS_Learn/23_Developers/limits/05_CI_CD_and_MLOps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks Git folder limits and reference - CI/CD and MLOps

[← Security, authentication, and tokens](<04_Security_authentication_and_tokens.md>) · [overview ↑](<_index.md>) · section 5/5 of [Azure Databricks Git folder limits and reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about size limits, supported features, security considerations, and CI/CD behavior for Databricks Git folders.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/limits](https://learn.microsoft.com/en-us/azure/databricks/repos/limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you run jobs against files in a Git folder, be aware of how Git operations can affect notebook state and MLflow experiments in ways that might not be obvious.

### Incoming changes clear the notebook state

Git operations that alter notebook source code result in loss of notebook state, including cell outputs, comments, version history, and widgets. For example, `git pull` can change notebook source code, requiring Git folders to overwrite the existing notebook. Operations like `git commit`, `push`, or creating a new branch don't affect source code and preserve notebook state.

Important

MLflow experiments don't work in Git folders with Databricks Runtime 14.x or earlier.

### MLflow experiments in Git folders

There are two types of MLflow experiments: *workspace* and *notebook*. See [Organize training runs with MLflow experiments](<../../15_Machine_learning/experiments/_index.md>).

- **Workspace experiments**: You can't create workspace MLflow experiments in Git folders. Log MLflow runs to an experiment created in a regular workspace folder. For multi-user collaboration, use a shared workspace folder.
- **Notebook experiments**: You can create notebook experiments in a Databricks Git folder. If you check your notebook into source control as an `.ipynb` file, MLflow runs log to an automatically created experiment. Source control doesn't check in the experiment or its runs. See [Create notebook experiment](<../../15_Machine_learning/experiments/02_Create_notebook_experiment.md#create-notebook-experiment>).

### Prevent data loss in MLflow experiments

Notebook MLflow experiments created using [Lakeflow Jobs with source code in a remote repository](<../../07_Data_Engineering/git/_index.md>) are stored in temporary storage. These experiments persist initially after workflow execution, but risk deletion during scheduled cleanup. Databricks recommends using workspace MLflow experiments with Jobs and remote Git sources.

Warning

Switching to a branch that doesn't contain the notebook risks losing the associated MLflow experiment data. This loss becomes permanent if you don't visit the prior branch within 30 days.

To recover missing experiment data before the 30-day expiry, restore the original notebook name, open the notebook, and click ![Experiment icon](<../../_media/experiment_056531_e91b29.png>) in the right pane. This triggers `mlflow.get_experiment_by_name()` and recovers the experiment and runs. After 30 days, Azure Databricks purges orphaned MLflow experiments for GDPR compliance.

To prevent data loss, avoid renaming notebooks in a repository. If you rename a notebook, immediately click the experiment icon in the right pane.

### Running jobs during Git operations

During a Git operation, some notebooks might be updated while others aren't yet, causing unpredictable behavior.

For example, if `notebook A` calls `notebook Z` using `%run` and a job starts during a Git operation, the job might run the latest `notebook A` with an older `notebook Z`. The job might fail or run notebooks from different commits.

To avoid this, configure job tasks to use your Git provider as the source instead of a workspace path. See [Use Git with Lakeflow Jobs](<../../07_Data_Engineering/git/_index.md>).

## Next steps

- Troubleshoot [Git folder errors](<../errors_troubleshooting.md>)
- Create and manage [Git folders](<../git_operations_with_repos/_index.md>)
- Set up [Git integration for Git folders](<../repos_setup/_index.md>)
