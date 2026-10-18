---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ssh_tunnel/02_Choose_an_SSH_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Databricks using an SSH tunnel - Choose an SSH connection

[← Requirements](<01_Requirements.md>) · [Connect to serverless compute →](<03_Connect_to_serverless_compute.md>) · section 2/9 of [Connect to Databricks using an SSH tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Connect Visual Studio Code, Cursor, or your terminal to Azure Databricks serverless or classic compute with the SSH tunnel to run Python and notebooks remotely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the connection method for your compute type:

| Compute | Connection method | Setup requirement |
| --- | --- | --- |
| Serverless compute | `databricks ssh connect` | No separate SSH setup step. Add `--ide vscode` or `--ide cursor` to launch an IDE. |
| Serverless GPU compute | `databricks ssh connect --accelerator <accelerator>` | No separate SSH setup step. Add `--ide vscode` or `--ide cursor` to launch an IDE. For supported accelerators, see [`--accelerator`](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/ssh-commands#connect). |
| Classic dedicated, single-user compute | Run `databricks ssh setup --name <connection-name>` in your terminal. Then start the SSH session from the IDE or run `ssh <connection-name>`. | Select a dedicated, single-user cluster that meets the classic compute requirements. Shared clusters are not supported. |

The SSH tunnel and the Databricks IDE extension are not compatible and should not be used together. For a comparison with Databricks Connect and other development options, see [Connect from your IDE](<../../23_Developers/ide_tools.md>).
