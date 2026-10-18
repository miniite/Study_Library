---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ssh_tunnel/04_Connect_to_classic_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Databricks using an SSH tunnel - Connect to classic compute

[← Connect to serverless compute](<03_Connect_to_serverless_compute.md>) · [Run Python and notebooks in the SSH session →](<05_Run_Python_and_notebooks_in_the_SS.md>) · section 4/9 of [Connect to Databricks using an SSH tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Connect Visual Studio Code, Cursor, or your terminal to Azure Databricks serverless or classic compute with the SSH tunnel to run Python and notebooks remotely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a reusable connection to a classic dedicated cluster, set up an SSH host name, then select that host in your IDE or connect from a terminal.

### Set up the SSH connection

Note

Setting up the SSH connection is only required if you are connecting to classic compute.

Run [databricks ssh setup](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/ssh-commands#setup) on your local machine. Replace `<connection-name>` with a name for this connection, such as `my-connection`:

```bash
databricks ssh setup --name <connection-name>
```

The CLI prompts you to select a cluster and adds a host entry to your SSH configuration. You can also select a cluster directly. Replace `<cluster-id>` with the ID of your dedicated cluster:

```bash
databricks ssh setup --name <connection-name> --cluster <cluster-id>
```

To configure how long the SSH server waits after the last client disconnects, add `--shutdown-delay` to the setup command. The default is 10 minutes. For example, to set a 30-minute delay for connections through this SSH host entry:

```bash
databricks ssh setup --name <connection-name> --cluster <cluster-id> --shutdown-delay 30m
```

Note

For IntelliJ users, Databricks recommends adding `--auto-start-cluster=false` to the setup command and starting the cluster manually before connecting. This is because JetBrains IDEs start all configured clusters on launch, which can result in unexpected compute charges.

### Connect using Visual Studio Code or Cursor

1. For Visual Studio Code, install the [Remote SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh). Cursor includes a remote SSH extension by default.
2. In the IDE main menu, click **View** > **Command Palette**. Select **Remote-SSH: Settings**. Alternatively, select **Preferences: Open User Settings (JSON)** to modify `settings.json` directly.
3. Under **Remote.SSH: Default Extensions** (or `remote.SSH.defaultExtensions` in `settings.json`), add `ms-Python.Python` and `ms-toolsai.jupyter`.

   If you are modifying `settings.json`:

   ```json
   "remote.SSH.defaultExtensions": [
       "ms-Python.Python",
       "ms-toolsai.jupyter"
   ]
   ```

   Note

   Optionally, increase the value of **Remote.SSH: Connect Timeout** (or `remote.SSH.connectTimeout` in `settings.json`) to further reduce the chance of timeout errors. The default timeout is 360.
4. In the Command Palette, select **Remote-SSH: Connect to Host**.
5. From the drop-down menu, select the connection you set up in the first step. The IDE proceeds to connect in a new window.

### Connect using IntelliJ IDEs

1. Follow the [Remote server tutorial](https://www.jetbrains.com/help/idea/remote-development-starting-page.html) to get set up.
2. On the new connection screen, enter:
   - **Username**: `root`
   - **Host**: `<connection-name>`

### Connect to classic compute from a terminal

Use the connection name you configured with `databricks ssh setup`:

```bash
ssh <connection-name>
```

For a direct connection without a reusable SSH host entry, you can also use the CLI. Replace `<cluster-id>` with your dedicated cluster ID:

```bash
databricks ssh connect --cluster <cluster-id>
```

See [databricks ssh connect](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/ssh-commands#connect).

## Open workspace projects through SSH

By default, the `databricks ssh connect` command opens to an ephemeral directory. To access workspace files, navigate to your workspace directory from the IDE or terminal:

- In Visual Studio Code or Cursor, from the Command Palette (**Cmd/Ctrl+Shift+P**) select **Open Folder** and navigate to `/Workspace/Users/<your-username>`.
- From a terminal window, change your directory: `cd /Workspace/Users/<your-username>`.

Note

Files in `/Workspace`, `/Volumes`, and `/dbfs` persist across cluster restarts. Files in `/home`, `/root`, and other local paths are ephemeral and lost on restart.
