---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ssh_tunnel/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Databricks using an SSH tunnel - Requirements

[← overview](<_index.md>) · [Choose an SSH connection →](<02_Choose_an_SSH_connection.md>) · section 1/9 of [Connect to Databricks using an SSH tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Connect Visual Studio Code, Cursor, or your terminal to Azure Databricks serverless or classic compute with the SSH tunnel to run Python and notebooks remotely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Start the SSH connection from your local machine. The tunnel cannot be launched from another remote environment or a Docker container.

To connect to serverless or classic compute, you must have:

- Databricks CLI version 1.5.0 or above installed on your local machine and authentication configured. Check your installed version with `databricks --version`. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- Either of the following:
  - Visual Studio Code version 1.110.0 (Universal) or above and the [Remote - SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) (1.0.46+) installed.
  - Cursor version 2.6.11 (Universal) or above.

To connect to serverless GPU compute, the AI Runtime feature must be enabled. See [AI Runtime](<../ai_runtime.md>).

### Additional requirements for classic compute

To connect to classic (dedicated, single-user) compute:

- The compute must be running Databricks Runtime 17.0 or above. See [Dedicated compute overview](<../../18_Compute/dedicated_overview.md>).
- Unity Catalog must be enabled.
- If a compute policy exists, it must not prohibit jobs execution.
- When using [Databricks Container Services for dedicated compute](<../../18_Compute/custom_containers/_index.md>), your Docker image must have `openssh-server` installed.
