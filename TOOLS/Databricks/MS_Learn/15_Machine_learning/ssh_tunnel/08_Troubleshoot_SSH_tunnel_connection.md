---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ssh_tunnel/08_Troubleshoot_SSH_tunnel_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Databricks using an SSH tunnel - Troubleshoot SSH tunnel connections

[← SSH tunnel limitations](<07_SSH_tunnel_limitations.md>) · [FAQ →](<09_FAQ.md>) · section 8/9 of [Connect to Databricks using an SSH tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Connect Visual Studio Code, Cursor, or your terminal to Azure Databricks serverless or classic compute with the SSH tunnel to run Python and notebooks remotely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Start with the symptom that matches the failure:

| Symptom | First check |
| --- | --- |
| The SSH connection fails or times out. | Check workspace HTTPS and WebSocket access. For classic compute, also check the cluster state and IDE timeout. See [SSH connection fails or times out](#ssh-fails). |
| The CLI reports that it cannot find `code`. | Install the Visual Studio Code shell command in your local `PATH`. See [`code` command not found](#code-not-found). |
| CLI authentication fails. | Check the CLI profile and, for classic compute, cluster permissions. See [CLI authentication errors](#cli-auth). |
| The CLI reports `invalid_grant` with `Refresh token is invalid`. | Sign in again to the workspace using the same CLI profile, then retry the connection. See [Refresh token is invalid](#refresh-token). |
| Python code or notebooks fail after connecting. | Check the selected interpreter or notebook kernel. See [Python code or notebooks fail in the SSH session](#code-fails). |
| Files disappear after a cluster restart. | Check whether the files were stored on an ephemeral local path. See [Files disappear or environment resets after cluster restart](#files-disappear). |

### SSH connection fails or times out

- For classic compute, verify that the cluster is running in the workspace UI.
- Check that your network, VPN, and firewall allow HTTPS and WebSocket traffic to your workspace domain. The SSH tunnel does not use port 22. It tunnels all traffic over the same HTTPS endpoint as other Databricks CLI commands. See [Configure domain name firewall rules](<../../26_Security_compliance/firewall_rules.md>).
- If a proxy or firewall inspects TLS traffic, check that it allows the WebSocket upgrade request. An intermediary that blocks or strips the upgrade causes the connection to fail or time out. Ask your network administrator to allow WebSocket upgrades to your workspace domain, or to bypass TLS inspection for that domain.
- If you connect through a corporate HTTP proxy, set the `HTTPS_PROXY` environment variable, or `NO_PROXY` to bypass the proxy for your workspace domain. The SSH tunnel uses the same proxy configuration as other Databricks CLI commands. See [Proxy server configuration](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/usage#proxy-server-configuration).
- Check that your local machine has HTTPS access to `github.com` and `release-assets.githubusercontent.com`.
- Increase the SSH timeout. See [Connect using Visual Studio Code or Cursor](#connect-vscode).
- For key mismatch errors, delete `~/.databricks/ssh-tunnel-keys` and re-run `databricks ssh setup`.
- For "remote host identification has changed" errors, check the `~/.ssh/known_hosts` file and delete entries related to your cluster.
- SSH sessions might drop after 1 hour and no more than 10 SSH connections can be made to a single cluster. See [SSH tunnel limitations](#limitations).

### `code` command not found

If you see `Error: exec: "code": executable file not found in $PATH`, open the Command Palette (**Cmd/Ctrl+Shift+P**), select **Shell Command: Install 'code' command in PATH**, and restart your IDE or terminal session.

### CLI authentication errors

- Sign in to your workspace using [databricks auth login](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/auth-commands).
- For classic compute, confirm that you have `CAN MANAGE` permissions on the cluster.

### Refresh token is invalid

If `databricks ssh connect` fails with `error getting token`, `invalid_grant`, and `Refresh token is invalid`, the authorization server rejected the CLI's saved OAuth refresh token. Sign in again to obtain a new session:

1. Identify the configuration profile for the workspace you want to connect to:

   ```bash
   databricks auth profiles --skip-validate
   ```
2. Sign in again using that profile. Replace `<workspace-url>` with the workspace URL, without the `/oidc/v1/token` path, and `<profile-name>` with the matching profile name:

   ```bash
   databricks auth login --host <workspace-url> --profile <profile-name>
   ```

   Complete the sign-in flow in your browser.
3. Retry the connection with the same profile:

   ```bash
   databricks ssh connect --ide vscode --profile <profile-name>
   ```

   Use `--ide cursor` for Cursor, or omit `--ide` for a terminal session.

If the error persists, check that the failed command targets the same workspace and profile you just signed in to. See [OAuth user-to-machine (U2M) authentication](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#u2m-auth).

### Python code or notebooks fail in the SSH session

- Select the Python environment provided by the SSH session. For a notebook, select that environment as the kernel. See [Run Python and notebooks in the SSH session](#run-code).
- IPYNB notebooks and `*.py` Databricks notebooks have access to Databricks globals, but Python `*.py` files don’t. See [Notebook behavior in SSH sessions](#notebook).

### Files disappear or environment resets after cluster restart

- Files in `/Workspace`, `/Volumes`, and `/dbfs` mounts persist across cluster restarts. Files in `/home`, `/root`, and other local paths are ephemeral and lost on restart.
- Use cluster library management for persistent dependencies. Automate reinstalls using init scripts if needed. See [What are init scripts?](<../../18_Compute/init_scripts.md>).

### SSH setup fails on Windows (WSL)

Run `databricks ssh setup` directly on Windows, not within WSL. The Windows Visual Studio Code instance cannot find SSH configurations created on the WSL side.
