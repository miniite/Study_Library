---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial_39d9f1/02_Step_1_Configure_Azure_Databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Run code from IntelliJ IDEA on classic compute - Step 1: Configure Azure Databricks authentication

[← Requirements](<01_Requirements.md>) · [Step 2: Create the project →](<03_Step_2_Create_the_project.md>) · section 2/5 of [Tutorial: Run code from IntelliJ IDEA on classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to run code on classic compute using Databricks Connect for Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial uses Azure Databricks [OAuth user-to-machine (U2M) authentication](<../oauth_u2m/_index.md>) and an Azure Databricks [configuration profile](<../config_profiles.md>) for authenticating with your Azure Databricks workspace. To use a different authentication type instead, see [Configure connection properties](<../cluster_config/_index.md>).

Configuring OAuth U2M authentication requires the Databricks CLI, as follows:

1. Install the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install):

   ### Linux, macOS

   Use [Homebrew](https://brew.sh/) to install the Databricks CLI by running the following commands:

   ```bash
   brew tap databricks/tap
   brew trust databricks/tap
   brew install databricks
   ```

   The `brew trust` command is required as of [Homebrew 6.0.0](https://docs.brew.sh/Tap-Trust).

   ### Windows

   You can use [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/), [Chocolatey](https://docs.chocolatey.org/en-us/choco/setup) or [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/about) to install the Databricks CLI. If you cannot use `winget`, Chocolatey, or WSL, you should skip this procedure and use the Command Prompt or PowerShell to [install the Databricks CLI from source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install#source-install) instead.

   Note

   Installing the Databricks CLI with Chocolatey is [Experimental](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

   To use `winget` to install the Databricks CLI, run the following two commands, and then restart your Command Prompt:

   ```bash
   winget search databricks
   winget install Databricks.DatabricksCLI
   ```

   To use Chocolatey to install the Databricks CLI, run the following command:

   ```bash
   choco install databricks-cli
   ```

   To use WSL to install the Databricks CLI:

   1. Install `curl` and `zip` through WSL. For more information, see your operating system's documentation.
   2. Use WSL to install the Databricks CLI by running the following command:

      ```bash
      curl -fsSL https://raw.githubusercontent.com/databricks/setup-cli/main/install.sh | sh
      ```
2. Confirm that the Databricks CLI is installed by running the following command, which displays the current version of the installed Databricks CLI. This version should be 0.205.0 or above:

   ```bash
   databricks -v
   ```

Initiate OAuth U2M authentication, as follows:

1. Use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) to initiate OAuth token management locally by running the following command for each target workspace.

   In the following command, replace `<workspace-url>` with your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.

   ```bash
   databricks auth login --configure-cluster --host <workspace-url>
   ```
2. The Databricks CLI prompts you to save the information that you entered as an Azure Databricks [configuration profile](<../config_profiles.md>). Press `Enter` to accept the suggested profile name, or enter the name of a new or existing profile. Any existing profile with the same name is overwritten with the information that you entered. You can use profiles to quickly switch your authentication context across multiple workspaces.

   To get a list of any existing profiles, in a separate terminal or command prompt, use the Databricks CLI to run the command `databricks auth profiles`. To view a specific profile's existing settings, run the command `databricks auth env --profile <profile-name>`.
3. In your web browser, complete the on-screen instructions to log in to your Azure Databricks workspace.
4. In the list of available clusters that appears in your terminal or command prompt, use your up arrow and down arrow keys to select the target Azure Databricks cluster in your workspace, and then press `Enter`. You can also type any part of the cluster's display name to filter the list of available clusters.
5. To view a profile's current OAuth token value and the token's upcoming expiration timestamp, run one of the following commands:

   - `databricks auth token --host <workspace-url>`
   - `databricks auth token -p <profile-name>`
   - `databricks auth token --host <workspace-url> -p <profile-name>`

   If you have multiple profiles with the same `--host` value, you might need to specify the `--host` and `-p` options together to help the Databricks CLI find the correct matching OAuth token information.
