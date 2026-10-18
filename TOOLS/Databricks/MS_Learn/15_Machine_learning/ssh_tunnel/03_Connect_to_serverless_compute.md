---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ssh_tunnel/03_Connect_to_serverless_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Databricks using an SSH tunnel - Connect to serverless compute

[← Choose an SSH connection](<02_Choose_an_SSH_connection.md>) · [Connect to classic compute →](<04_Connect_to_classic_compute.md>) · section 3/9 of [Connect to Databricks using an SSH tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Connect Visual Studio Code, Cursor, or your terminal to Azure Databricks serverless or classic compute with the SSH tunnel to run Python and notebooks remotely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Upon meeting the requirements above, run [databricks ssh connect](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/ssh-commands#connect) from your terminal or IDE.

The `--ide` value selects the editor to launch, regardless of which editor or terminal you run the command from.

### Visual Studio Code

```bash
databricks ssh connect --ide vscode
```

The CLI opens a Visual Studio Code window connected to the remote compute.

### Cursor

```bash
databricks ssh connect --ide cursor
```

The CLI opens a Cursor window connected to the remote compute.

### Terminal

```bash
databricks ssh connect
```

The CLI starts an interactive SSH session.

For command options, including named connections and authentication profiles, see [databricks ssh connect](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/ssh-commands#connect).

After connecting, [open your workspace project](#open) and [select the Python environment](#run-code). If the connection fails, see [Troubleshoot SSH tunnel connections](#troubleshooting).

### Connect to serverless GPU compute with AI Runtime

With AI Runtime enabled, add `--accelerator` to use GPU compute:

```bash
databricks ssh connect --accelerator GPU_1xA10
```

`databricks ssh connect` gives you an interactive session on a single node. For long-running training jobs or multi-node distributed training, submit the workload with `databricks air` instead. See [Use the Databricks CLI with AI Runtime](<../cli.md>).
