---
id: "TOOLS/Databricks/MS_Learn/23_Developers/mlops_stacks/01_Requirements_Step_1_Set_up_authent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/mlops-stacks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles for MLOps Stacks - Requirements + Step 1: Set up authentication

[← overview](<_index.md>) · [Step 2: Create the bundle project →](<02_Step_2_Create_the_bundle_project.md>) · section 1/2 of [Declarative Automation Bundles for MLOps Stacks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn about how to use Declarative Automation Bundles to work with MLOps Stacks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/mlops-stacks](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/mlops-stacks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Make sure that the target remote workspace has workspace files enabled. See [What are workspace files?](<../../06_Data_guides/workspace.md>).
- On your development machine, make sure that Databricks CLI version 0.212.2 or above is installed. To check your installed Databricks CLI version, run the command `databricks -v`. To update your Databricks CLI version, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install). (Bundles do not work with Databricks CLI versions 0.18 and below.)

Configure the Databricks CLI for authentication.

This article assumes that you want to use OAuth user-to-machine (U2M) authentication and a corresponding Azure Databricks configuration profile named `DEFAULT` for authentication.

Note

U2M authentication is appropriate for trying out these steps in real time. For fully automated workflows, Databricks recommends that you use OAuth machine-to-machine (M2M) authentication instead. See the M2M authentication setup instructions in [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>).

1. Use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) to initiate OAuth token management locally by running the following command for each target workspace.

   In the following command, replace `<workspace-url>` with your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.

   ```bash
   databricks auth login --host <workspace-url>
   ```
2. The Databricks CLI prompts you to save the information that you entered as an Azure Databricks [configuration profile](<../config_profiles.md>). Press `Enter` to accept the suggested profile name, or enter the name of a new or existing profile. Any existing profile with the same name is overwritten with the information that you entered. You can use profiles to quickly switch your authentication context across multiple workspaces.

   To get a list of any existing profiles, in a separate terminal or command prompt, use the Databricks CLI to run the command `databricks auth profiles`. To view a specific profile's existing settings, run the command `databricks auth env --profile <profile-name>`.
3. In your web browser, complete the on-screen instructions to log in to your Azure Databricks workspace.
4. To view a profile's current OAuth token value and the token's upcoming expiration timestamp, run one of the following commands:

   - `databricks auth token --host <workspace-url>`
   - `databricks auth token -p <profile-name>`
   - `databricks auth token --host <workspace-url> -p <profile-name>`

   If you have multiple profiles with the same `--host` value, you might need to specify the `--host` and `-p` options together to help the Databricks CLI find the correct matching OAuth token information.
