---
id: "TOOLS/Databricks/MS_Learn/18_Compute/dependencies/07_Configure_environment_for_job_task"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the serverless environment - Configure environment for job tasks

[← Reset the environment dependencies](<06_Reset_the_environment_dependencies.md>) · [overview ↑](<_index.md>) · section 7/7 of [Configure the serverless environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to manage the environment, dependencies, memory size, and serverless usage policy in your serverless notebooks and job tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each job task runs in an isolated environment that includes a base environment and any additional libraries you specify. The base environment sets the Python and Scala runtime version and pre-installed libraries. Tasks inherit the default set of installed libraries from the environment version. To see what's included, see the **Installed Python libraries** or **Installed Java and Scala libraries** section of the [environment version](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/#environment-version) you're using.

You can supplement the pre-installed libraries with libraries from [workspace files](<../../06_Data_guides/workspace.md>), Unity Catalog [volumes](<../../06_Data_guides/volumes/_index.md>), or public package repositories. Only dependencies required for the task are installed at runtime.

To pass environment variables to the application code in your tasks, see [Configure environment variables for serverless jobs](<../../07_Data_Engineering/environment_variables/_index.md>).

Important

Selecting a managed base environment is in beta. The **Base environment** drop-down in the **Configure environment** dialog enables you to select from Databricks-provided environments (such as Standard and ML) or workspace-configured environments. Without this feature, the dialog shows an **Environment version** drop-down instead. Workspace administrators can enable this feature from the **Previews** page.

![Configure environment dialog showing the Base environment drop-down expanded with Databricks environments and Workspace environments sections](<../../_media/jobs_configure_environment_base_env_808b_f1a132.png>)

### Configure the environment by task type

How you configure environments in a job depends on the task type:

#### Notebook tasks

Notebook tasks default to **Notebook Environment**, which uses the notebook's own configured base environment and dependencies. You can override this with a job-level environment.

![Environment and Libraries drop-down for a notebook task showing Notebook Environment and Jobs Environment options](<../../_media/jobs_notebook_task_environment_dropdown_73d984.png>)

To configure a job-level environment:

1. In the task configuration, click the **Environment and Libraries** drop-down menu.
2. In **Jobs Environment**, click the pencil icon next to **Default**, or click **+ Add new jobs environment**.
3. In the **Configure environment** dialog, select from the **Base environment** drop-down menu:
   - **Databricks environments**: Azure Databricks-provided options such as **Standard** and **ML**.
   - **Workspace environments**: Custom environments configured by your workspace administrator. See [Manage workspace base environments](<../../25_Administration/base_environment/_index.md>).
   - **More**: Previous versions and **Custom** (specify a YAML file).
4. Under **Dependencies**, add any additional libraries. You can specify a library in any format valid in a [requirements.txt](https://pip.pypa.io/en/stable/reference/requirements-file-format/) file, or use an absolute path to a workspace file or Unity Catalog volume.
5. Click **Confirm**.

Note

If your workspace does not have the workspace base environment for jobs preview enabled, the **Configure environment** dialog shows an **Environment version** drop-down instead of **Base environment**.

To configure the environment, select a version, then click **+ Add library**. You can specify a workspace file path (starting with `/Workspace/`), a Unity Catalog volume path (starting with `/Volumes/`), or a requirements file reference (for example, `-r /Workspace/path/to/requirements.txt`).

#### Python script and Python wheel tasks

Python script and Python wheel tasks require an environment to be configured.

![Environment and Libraries section for a Python wheel task showing the Add dependency link](<../../_media/jobs_python_task_add_dependency_dc0e19_ca7e79.png>)

1. In the task configuration, under **Environment and Libraries**, click **+ Add dependency**.
2. In the **Configure environment** dialog, select from the **Base environment** drop-down menu:
   - **Databricks environments**: Azure Databricks-provided options such as **Standard** and **ML**.
   - **Workspace environments**: Custom environments configured by your workspace administrator. See [Manage workspace base environments](<../../25_Administration/base_environment/_index.md>).
   - **More**: Previous versions and **Custom** (specify a YAML file).
3. Under **Dependencies**, add any additional libraries.
4. Click **Confirm**.

Note

If your workspace does not have the workspace base environment for jobs preview enabled, the **Configure environment** dialog shows an **Environment version** drop-down instead of **Base environment**.

To configure the environment, select a version, then click **+ Add library**. You can specify a workspace file path (starting with `/Workspace/`), a Unity Catalog volume path (starting with `/Volumes/`), or a requirements file reference (for example, `-r /Workspace/path/to/requirements.txt`).

#### Dbt tasks

DBT tasks use a job-level environment for library configuration.

![Environment and Libraries drop-down for a dbt task showing Jobs Environment options](<../../_media/jobs_dbt_task_environment_dropdown_23e09_a332e7.png>)

To configure a job-level environment:

1. In the task configuration, click the **Environment and Libraries** drop-down menu.
2. In **Jobs Environment**, click the pencil icon next to an existing environment, or click **+ Add new jobs environment**.
3. In the **Configure environment** dialog, select from the **Base environment** drop-down menu:
   - **Databricks environments**: Azure Databricks-provided options such as **Standard** and **ML**.
   - **Workspace environments**: Custom environments configured by your workspace administrator. See [Manage workspace base environments](<../../25_Administration/base_environment/_index.md>).
   - **More**: Previous versions and **Custom** (specify a YAML file).
4. Under **Dependencies**, add any additional libraries. You can specify a library in any format valid in a [requirements.txt](https://pip.pypa.io/en/stable/reference/requirements-file-format/) file, or use an absolute path to a workspace file or Unity Catalog volume.
5. Click **Confirm**.

Note

If your workspace does not have the workspace base environment for jobs preview enabled, the **Configure environment** dialog shows an **Environment version** drop-down instead of **Base environment**.

To configure the environment, select a version, then click **+ Add library**. You can specify a workspace file path (starting with `/Workspace/`), a Unity Catalog volume path (starting with `/Volumes/`), or a requirements file reference (for example, `-r /Workspace/path/to/requirements.txt`).

#### JAR tasks

Workspace base environments are not supported for JAR tasks. To configure the environment for a JAR task:

![Environment and Libraries section for a JAR task showing the Add JAR dependency link](<../../_media/jobs_jar_task_add_dependency_30564d_465cc8.png>)

1. In the task configuration, under **Environment and Libraries**, click **+ Add JAR dependency**.
2. In the **Configure environment** dialog:
   - Optionally, enter a path to a YAML file in the **Base environment** field.
   - Select an environment version from the **Environment version** drop-down menu.
   - Under **JAR Dependencies**, add the paths to your JAR files.
3. Click **Confirm**.

To create a custom YAML-based base environment, see [Create a custom environment specification](#create-a-custom-environment-specification).

### Environment and compute compatibility

The base environment you select must be compatible with the task's compute type. For example, an environment built for GPU compute is not compatible with CPU compute. In the jobs UI, incompatible environments are unavailable in the base environment drop-down menu.

When you configure a notebook task, the compute type (CPU or GPU) and base environment can each come from either the job settings or the notebook settings.

- If you set a hardware accelerator (GPU) at the job level, you must also select a base environment at the job level. You cannot use the notebook's environment with a job-level accelerator.
- If you have job tasks that reference a notebook, and you update the referenced notebook's compute type (for example, from CPU to GPU), existing tasks might become incompatible with their configured environment. Review your job's environment settings after changing the notebook's compute configuration.
- For API users: if you set the base environment at the job level but the notebook defines the compute type, Azure Databricks validates compatibility at runtime, not at job creation time. If the configuration is incompatible, the run fails with an error.
