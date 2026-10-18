---
id: "TOOLS/Databricks/MS_Learn/14_Agent_meta_harness_Omnigent/quickstart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/14_Agent_meta_harness_Omnigent"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/omnigent/quickstart"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Omnigent quickstart

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/omnigent/quickstart)

<!-- explainer:start -->
> **From Microsoft Learn** - Set up Omnigent against a Databricks workspace: choose a managed host or install the CLI on your own machine, then launch your first agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/omnigent/quickstart](https://learn.microsoft.com/en-us/azure/databricks/omnigent/quickstart); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Omnigent is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). For the open-source documentation, see the [Omnigent documentation](https://omnigent.ai/).

Omnigent on Azure Databricks is a managed deployment of the server integrated with your workspace identity provider and Unity Gateway. This server coordinates your sessions and allows you to collaborate with others. This page covers the setup that is specific to Azure Databricks. See the [open-source Omnigent documentation](https://omnigent.ai/) for more information about Omnigent features and capabilities.

## Prerequisites

You must have:

- The **Omnigent** preview enabled for your workspace. See [Manage workspace-level previews](<../25_Administration/manage_previews.md#workspace>).
- A workspace in a region that supports Unity Gateway. See [Databricks feature availability by region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support).

To install Omnigent using the CLI, you must have:

- Python 3.12+
- Node.js 22 LTS with npm
- tmux (macOS and Linux only)

## Choose a host or runner

Managed Omnigent runs the server on Azure Databricks. The host or runner where your agent does its work is your own machine. You install the Omnigent CLI and register your laptop or a VM as a host so agents can access local files, tools, or networks. This host is only available while the machine is powered on and the `omni host` process is running.

You sign in with your Azure Databricks workspace identity, and your sessions appear in the `<workspace-url>/omnigent` UI where they can be shared with other workspace users.

## Launch Omnigent on your own machine

Install the Omnigent CLI and register your laptop or a VM as a host. The machine you register becomes the execution environment for your agents, so choose the machine that has access to the tools, files, and network your agent needs. This host is only available while the machine is powered on and the `omni host` process is running.

1. Install Omnigent with the `databricks` extra, which adds the managed-platform integration.

   Note

   On Windows, use the **UV** tab, because the install script supports only macOS and Linux. The tmux-based terminal wrappers are not available on Windows, and agents run without file system or network isolation. See the Windows section of the [Omnigent README](https://github.com/omnigent-ai/omnigent#1-install).

   ### Install script

   ```bash
   curl -fsSL https://omnigent.ai/install.sh | sh -s -- --extra "databricks"
   ```

   ### UV

   ```bash
   uv tool install "omnigent[databricks]"
   ```

   ### Pip

   ```bash
   pip install "omnigent[databricks]"
   ```
2. Set up model credentials. Run `omni setup`:

   ```bash
   omni setup
   ```

   ![Running omni setup in the terminal to start adding harness credentials.](<../_media/omni_setup_8905cc_45f7c4.png>)
3. Credentials are scoped per harness, so you must select a harness, then choose how to provide its credentials.

   - To invoke your workspace's [Foundation Model APIs](<../12_Unity_Gateway/foundation_model_apis.md>), choose **Databricks** and enter your workspace URL. This signs you into the workspace and routes that harness's model calls through Unity Gateway, so there are no API keys to manage and usage is governed and billed there.
   - Otherwise, provide your own API key, subscription, or gateway.
4. Sign in with your Azure Databricks identity and register the machine as an Omnigent [host](https://omnigent.ai/docs/deploy/overview#runner):

   ```bash
   omni login <workspace-url>
   omni host --server <workspace-url>
   ```
5. In your web browser, go to `<workspace-url>/omnigent`.
6. Select **New session**.
7. Open the host picker and select the machine you registered. The host you select determines the execution environment the agent runs in, so pick the host that has access to the tools, files, and network your agent needs.

   ![The Omnigent workspace UI host picker with a registered local host selected.](<../_media/omnigent_local_host_5ea9bc_4aeff7.png>)
8. Describe a task in the composer and send it to start the session.

## Connect the desktop app or mobile app

The Omnigent desktop app is optional and available on macOS, Windows, and Linux. [Install the desktop app](https://omnigent.ai/docs/interact/desktop), then after you have created a host, select **Connect to new server** in the app and enter your workspace URL.

The Omnigent mobile app connects the same way. Install it from the App Store or use the mobile web UI in any phone browser, then enter your workspace URL. For install and setup details, see [the Omnigent mobile docs](https://omnigent.ai/docs/interact/mobile).

If your workspace restricts network access, an admin may need to allow mobile devices to reach the workspace before you can connect. See [Mobile network access](<identity_access.md#mobile-network-access>).
