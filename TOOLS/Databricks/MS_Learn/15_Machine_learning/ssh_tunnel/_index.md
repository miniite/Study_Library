---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ssh_tunnel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Databricks using an SSH tunnel

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect Visual Studio Code, Cursor, or your terminal to Azure Databricks serverless or classic compute with the SSH tunnel to run Python and notebooks remotely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Cost and pricing for features in Beta are subject to change.

The Azure Databricks SSH ([Secure Shell](https://en.wikipedia.org/wiki/Secure_Shell)) tunnel connects Visual Studio Code, Cursor, or your terminal to the Databricks workspace and Azure Databricks serverless, serverless GPU, or classic compute. Use it to edit workspace files and run or debug Python scripts and notebooks, with your Python environment and code execution on the remote compute. Connect directly to serverless compute, or set up a reusable SSH connection to a dedicated classic cluster.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Choose an SSH connection](<02_Choose_an_SSH_connection.md>)
3. [Connect to serverless compute](<03_Connect_to_serverless_compute.md>)
4. [Connect to classic compute](<04_Connect_to_classic_compute.md>)
5. [Run Python and notebooks in the SSH session](<05_Run_Python_and_notebooks_in_the_SS.md>)
6. [Manage dependencies for SSH sessions](<06_Manage_dependencies_for_SSH_sessio.md>)
7. [SSH tunnel limitations](<07_SSH_tunnel_limitations.md>)
8. [Troubleshoot SSH tunnel connections](<08_Troubleshoot_SSH_tunnel_connection.md>)
9. [FAQ](<09_FAQ.md>)
