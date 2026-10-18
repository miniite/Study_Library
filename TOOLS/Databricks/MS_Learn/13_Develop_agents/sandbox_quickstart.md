---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/sandbox_quickstart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/sandbox-quickstart"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Sandbox quickstart

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/sandbox-quickstart)

<!-- explainer:start -->
> **From Microsoft Learn** - Run code in a Databricks Sandbox from an Agent Bricks agent tool, the Databricks SDK for Python, the Databricks CLI over SSH, or Omnigent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/sandbox-quickstart](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/sandbox-quickstart); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To enable this feature preview in the workspace, opt into the **Databricks Sandbox** setting in the workspace Previews page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

Databricks Sandbox runs code in an isolated, serverless environment, so agents can safely run the code they write. You can use a sandbox from an agent, from Python code, or from a terminal. Each of the following paths works on its own, so choose the one that matches how you work:

- [Give an existing agent a sandbox tool](#agent-tool) so that the agent runs the code it writes in a sandbox.
- [Use the Python SDK](#sdk) to create sandboxes and run commands from Python code.
- [Use the Databricks CLI](#cli) to create a sandbox and connect to it over SSH.

For an overview of Databricks Sandbox, including compute size, storage, and limitations, see [Databricks Sandbox](<sandbox.md>).

## Requirements

- Your workspace must be in a supported region. See [Features with limited regional availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support).
- To use the SDK, Python 3.10 and above.
- To use the Databricks CLI, [install the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) and authenticate it with [`databricks auth login`](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/auth-commands).

## Give an existing agent a sandbox tool to safely execute code

Use this path when you build your agent with the [Agent Bricks CLI](<agent_bricks_cli/_index.md>) and want the agent to run the code it writes, such as data analysis in Python, without that code running in the agent's own environment.

You don't create a sandbox first. The sandbox tool connects your agent to the Azure Databricks-managed `system.ai.sandbox` service, which runs the agent's code in a sandbox for you. You configure only which data the sandbox can access and whether it can write.

To add the tool, run `agentbricks tools add sandbox` with one or more scopes that limit which data the sandbox can access:

```bash
# Read one table.
agentbricks tools add sandbox --scope table:samples.nyctaxi.trips

# Read a volume and a workspace folder.
agentbricks tools add sandbox --scope volume:main.default.reports --scope workspace:/Workspace/Shared/data

# Allow writes to a volume.
agentbricks tools add sandbox --scope volume:main.default.output --permission read_write
```

The command records the tool in the project's `agent.toml`, and the agent calls the sandbox at runtime through the `system.ai.sandbox` MCP service. By default, the sandbox runs with the permissions of the user who sent the request. To use the app's service principal instead, add `--auth app`. When you deploy with `agentbricks deploy`, Agent Bricks grants the app's service principal access to the scoped resources for tools that use `--auth app`.

## Use the Python SDK to create a sandbox

Use this path when you want to create sandboxes and run commands in them from your own Python code, such as an application or a custom agent that manages its own sandboxes. The Databricks SDK for Python is the recommended way to work with sandboxes from code.

1. Install or upgrade the SDK:

   ```bash
   pip install --upgrade databricks-sdk
   ```
2. Create a sandbox:

   ```python
   from databricks.sdk import WorkspaceClient
   from databricks.sdk.service.sandbox import Sandbox

   w = WorkspaceClient()

   created = w.sandbox.create_sandbox(
       sandbox=Sandbox(),
       sandbox_id="my-sandbox",
   )
   print(created.name)   # "sandboxes/my-sandbox"
   ```
3. Run a command in the sandbox. The command runs directly, without a shell, so to run a shell command, call `/bin/bash -c`:

   ```python
   from google.protobuf.duration_pb2 import Duration

   resp = w.sandbox.execute_command_sync(
       "sandboxes/my-sandbox",
       "/bin/bash",
       args=["-c", "echo hello world && whoami"],
       execution_timeout=Duration(seconds=30),
   )
   print(resp.exit_code)   # 0
   print(resp.stdout)      # "hello world\nsandbox-agent\n"
   ```
4. Delete the sandbox when you're done. Deleting a sandbox removes its home directory and stops billing for it:

   ```python
   w.sandbox.delete_sandbox("sandboxes/my-sandbox")
   ```

To get, list, update, stop, and restart sandboxes, see [Create and manage sandboxes with the SDK](<sandbox_usage_guide.md>).

## Use the Databricks CLI to create a sandbox

Use this path when you want to work in a sandbox interactively from a terminal. Connect to a sandbox over SSH to run longer agent tasks without keeping your local machine active. For example, you can drive a coding agent from the Databricks CLI, or connect a desktop IDE or an agent harness such as Cursor, Claude, or Codex.

To create a sandbox and connect to it, run:

```bash
databricks sandbox create      # create your sandbox
databricks sandbox register    # optional: register SSH keys
databricks sandbox ssh         # SSH to your default sandbox
```

When you connect, the Databricks CLI in the sandbox is installed and authenticated to the workspace where the sandbox runs. If your workspace has Unity Gateway configured, Azure Databricks also configures common coding harnesses, such as Claude and Codex, to use it the first time you connect. See [Create a custom model service](<../12_Unity_Gateway/model_services/_index.md>) . To use Git from the sandbox, configure Git credentials. See [Connect your Git provider to Databricks](<../23_Developers/get_access_tokens_from_git_provider/_index.md>).

For all commands, run `databricks sandbox -h`, or see [`sandbox` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/sandbox-commands).

## Additional resources

- [Databricks Sandbox](<sandbox.md>)
- [Create and manage sandboxes with the SDK](<sandbox_usage_guide.md>)
- [`sandbox` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/sandbox-commands)
- [Databricks SDK for Python sandbox reference](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/sandbox/sandbox.html)
