---
id: "TOOLS/Databricks/MS_Learn/18_Compute/web_terminal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/web-terminal"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run shell commands in Azure Databricks web terminal

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/web-terminal)

<!-- explainer:start -->
> **From Microsoft Learn** - Azure Databricks web terminal provides an interactive way to run shell commands and use editors, such as Vim or Emacs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/web-terminal](https://learn.microsoft.com/en-us/azure/databricks/compute/web-terminal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Databricks web terminal provides a convenient and highly interactive way to run shell commands in a command-line interface (CLI), including [Databricks CLI commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/), to take actions on Databricks objects programmatically. It's especially useful for advanced use cases, such as batch operations on multiple files, which existing user interfaces (UIs) might not fully support.

Multiple users can use the web terminal on one compute.

The web terminal is available on classic compute, serverless CPU compute, and serverless GPU compute (AI Runtime). Support for serverless GPU compute (AI Runtime) is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can use the web terminal to do the following:

- Make quick file edits using Vim or Emacs.
- Monitor resource usage with commands like `htop` (cluster usage) or `nvidia-smi` (GPU usage).
- Run non-Spark Python scripts.
- Execute file operations with shell commands such as `mv` and `mkdir`.
- Install and manage libraries on compute.
- Use the Databricks CLI to automate various aspects of Azure Databricks.

## Requirements

Warning

Azure Databricks proxies the web terminal service from port 7681 on the compute's Spark driver. This web proxy is intended for use only with the web terminal. If the port is occupied when the compute starts or there is some sort of conflict, the web terminal might not work as expected. If other web services are launched on port 7681, compute users might be exposed to potential security exploits. Neither Databricks nor Microsoft is responsible for any issues that result from the installation of unsupported software on a compute.

- Web terminal is disabled by default for all workspace users. To enable it, see [Enable the web terminal](<../25_Administration/web_terminal.md>).
- [CAN ATTACH TO](<clusters_manage/_index.md>) permission on a compute.
- To use the web terminal with standard access mode (formerly shared access mode), the compute must be on Databricks Runtime 15.1 or above.

- The web terminal on serverless GPU compute (AI Runtime) requires environment version 5 or above.

## Launch the web terminal

You can launch the web terminal from the compute details page or from a notebook.

### From a notebook

To launch the web terminal from a notebook:

1. Connect the notebook to compute.
2. At the bottom of the notebook's right sidebar, click the terminal icon ![Terminal icon.](<../_media/terminalicon_19ab69_20e65d.svg>) to launch the web terminal.
3. Alternatively, click the attached compute drop-down, hover over the attached compute, then click **Web Terminal**.

The web terminal opens in a panel at the bottom of the screen. The buttons at the upper-right of the panel allow you to:

- ![New window icon.](<../_media/newwindowicon_94a5fe_ccd33b.svg>) Open a new terminal session in a new tab.
- ![Sync icon.](<../_media/syncicon_99878b_3ae419.svg>) Reload a terminal session.
- ![Close icon.](<../_media/closeicon_1b2919_56684f.svg>) Close the bottom panel. To reopen the panel, click ![Terminal icon.](<../_media/terminalicon_19ab69_20e65d.svg>) at the bottom of the right sidebar.

### From the compute details page

To launch the web terminal from the compute details page:

1. On the workspace's sidebar, click **Compute**.
2. On the **All-purpose compute** tab, click the name of the compute.
3. Click **Start** to start the compute.
4. On the **Apps** tab, click **Web Terminal**.

A new tab opens with the web terminal UI and the Bash prompt.

## Use web terminal

In the web terminal, you can run commands from root inside the container of the compute driver node.

Each user can have up to 100 active web terminal sessions (tabs) open. Idle web terminal sessions may time out and the web terminal web application will reconnect, resulting in a new shell process. If you want to keep your Bash session, Databricks recommends using [tmux](https://www.man7.org/linux/man-pages/man1/tmux.1.html).

### Run Databricks CLI commands

You can also use the web terminal to run Databricks CLI commands. The available CLI is always the latest version, and authentication is based on the current user.

Note

Configuration profile commands are not supported when running CLI commands in the web terminal. This is because the web terminal uses environment variables to authenticate to the CLI, which precedes configuration profiles in the [authentication order of evaluation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#auth-eval).

The compute must meet the following requirements:

- Databricks Runtime 15.0 or above

- The workspace must not be enabled for Private Link

Launch the web terminal and run the following command to output information about the current user:

```bash
   databricks current-user me
```

Bundle commands are also available, which allows you to create and manage your [Declarative Automation Bundles](<../23_Developers/bundles_ac2b9f.md>) directly from the web terminal within the Databricks workspace. For example, to create, deploy, and run a simple bundle using the default template:

1. From the web terminal root, navigate to your workspace home and run `bundle init`:

   ```bash
   cd /Workspace/Users/someone@example.com
   databricks bundle init
   ```
2. Accept the default template prompts, then change to the bundle directory and deploy it:

   ```bash
   cd my_project
   databricks bundle deploy
   ```

   You can view the deployed `my_project` bundle in the Databricks workspace UI.
3. Finally, run the default job in the bundle:

   ```bash
   databricks bundle run my_project_job
   ```

   Navigate to **Job Runs** to see the running job.

## Configure your web terminal

You can set persistent configurations for your web terminal using .bashrc configuration files.

Databricks automatically sources files named .bashrc from your workspace file system's home folder. Settings from these files are automatically activated each time you start a new terminal session.

If you want to source any other files (such as .zshrc) for your web terminal experience, source them from your .bashrc file to persist the configuration.

Save all configuration files in your workspace folder where you can configure them using a text editor.

## Limitations

- Azure Databricks does not support running Spark jobs from the web terminal.
- Azure Databricks web terminal is not available in the following compute types:
  - Jobs compute
  - Compute launched with the `DISABLE_WEB_TERMINAL=true` environment variable set.
  - [Standard compute](<standard_overview.md>) on Databricks Runtime version below 15.1.
  - [Standard compute](<standard_overview.md>) with ARM instance types on Databricks Runtime below 16.4.
  - Serverless compute using serverless environment version 1.
  - Compute launched with the Spark configuration `spark.databricks.pyspark.enableProcessIsolation` set to `true`.

- On serverless GPU compute (AI Runtime), the web terminal is available only in the regions where serverless GPU compute is supported: `westus`, `eastus`, `eastus2`, `centralus`, and `northcentralus`.

- There is a hard limit of 12 hours since the initial page load, after which any connection, even if active, will be terminated. You can refresh the web terminal to reconnect. Databricks recommends using [tmux](https://www.man7.org/linux/man-pages/man1/tmux.1.html) to preserve your shell session.
- ARM compute resources on Databricks Runtime below 16.4 cannot use web terminals to access workspace files, including files in Git folders.
- Enabling [Docker Container Services](<custom_containers/_index.md>) disables web terminal.
