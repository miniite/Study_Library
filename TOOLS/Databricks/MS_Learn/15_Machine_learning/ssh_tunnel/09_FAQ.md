---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ssh_tunnel/09_FAQ"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Databricks using an SSH tunnel - FAQ

[← Troubleshoot SSH tunnel connections](<08_Troubleshoot_SSH_tunnel_connection.md>) · [overview ↑](<_index.md>) · section 9/9 of [Connect to Databricks using an SSH tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Connect Visual Studio Code, Cursor, or your terminal to Azure Databricks serverless or classic compute with the SSH tunnel to run Python and notebooks remotely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Does serverless compute require SSH setup?

No. After installing and authenticating the Databricks CLI, use `databricks ssh connect` for serverless compute. The `databricks ssh setup` command configures reusable SSH host entries for classic dedicated compute.

### Does the Databricks SSH tunnel require port 22?

No. The SSH tunnel carries traffic over HTTPS to your workspace domain and requires WebSocket support. Your network, VPN, firewall, and proxy must allow that traffic. See [SSH connection fails or times out](#ssh-fails).

### How is the SSH tunnel different from Databricks Connect?

Databricks Connect allows you to write code using Spark APIs and run them remotely on Databricks compute instead of in the local Spark session. The Databricks Visual Studio Code extension uses Databricks Connect to provide built-in debugging of user code on Databricks.

The SSH tunnel allows you to access the workspace from your IDE and moves your entire development environment onto the compute. Python, the kernel, and code execution run on Azure Databricks with access to the compute resources.

### How is my code and data secured?

SSH traffic is encrypted end-to-end, and code runs on the Azure Databricks compute you connect to. Authentication uses the Databricks CLI and your configured workspace profile. See [What authentication methods are supported?](#authentication-methods).

### Which IDEs are supported?

Visual Studio Code and Cursor are officially supported. Any IDE with SSH capabilities is compatible, but only VS Code and Cursor are tested.

### Are all Databricks notebook features available from the IDE?

Some features such as `display()`, `dbutils`, and `%sql` are available with limitations or manual setup. See [Notebook behavior in SSH sessions](#notebook).

### Will my cluster start automatically when I connect using the SSH tunnel?

Yes, but if it takes longer to start the cluster than the connect timeout, the connection attempt will fail. To prevent this, increase the value of **Remote.SSH: Connect Timeout** from the command palette (or `remote.SSH.connectTimeout` in `settings.json`) to further reduce the chance of timeout errors.

### How do I know if my cluster is running?

Navigate to **Compute** in the Databricks workspace UI, and check the status of the cluster. The cluster must show *Running* for SSH connection to work.

### How do I disconnect my SSH/IDE session?

You can disconnect a session by closing your IDE window, using the **Disconnect** option in your IDE, closing your SSH terminal, or running the `exit` command in the terminal.

### How do I stop the cluster and avoid charges when I'm not working?

To stop immediately, terminate the cluster from the workspace UI. Navigate to **Compute** in the Databricks workspace UI, find your cluster, and click **Terminate** or **Stop**.

Set a short **auto-termination** policy on your cluster from the workspace UI. After you disconnect, the SSH server waits for the `shutdown-delay` period (default: 10 minutes), then the cluster's idle timeout applies.

### How should I handle persistent dependencies?

Dependencies installed during a session are lost after cluster restart. Use persistent storage (`/Workspace/Users/<your-username>`) for requirements and setup scripts. Use cluster libraries or init scripts for automation.

### What authentication methods are supported?

Authentication uses the Databricks CLI and your `~/.databrickscfg` profiles file. SSH keys are handled by the SSH tunnel.

### Can I connect to external databases or services from the cluster?

Yes, as long as your cluster networking allows outbound connections and you have the necessary libraries.

### Can I use additional IDE extensions?

Most extensions work when installed within your remote SSH session, depending on your IDE and cluster. Visual Studio Code by default doesn’t install local extensions on remote hosts. You can manually install them by opening the extensions panel and enabling your local extensions on the remote host. You can also configure Visual Studio Code to always install certain extensions remotely. See [Connect to Databricks](#connect).

### Does the SSH tunnel support Private Link?

Yes, however workspace admins must allowlist URLs of Visual Studio Code and Cursor extension marketplaces. Your local machine must also have the ability to access the internet.
