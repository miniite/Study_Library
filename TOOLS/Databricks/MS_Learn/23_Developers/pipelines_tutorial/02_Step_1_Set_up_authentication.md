---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pipelines_tutorial/02_Step_1_Set_up_authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipelines with Declarative Automation Bundles - Step 1: Set up authentication

[← Requirements](<01_Requirements.md>) · [Step 3: Explore the bundle →](<03_Step_3_Explore_the_bundle.md>) · section 2/5 of [Develop pipelines with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

First, set up authentication between the Databricks CLI on your development machine and your Azure Databricks workspace. This page assumes that you want to use OAuth user-to-machine (U2M) authentication and a corresponding Azure Databricks configuration profile named `DEFAULT` for authentication.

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

## Step 2: Create the bundle

Initialize a bundle with a pipeline:

1. Use your terminal or command prompt to switch to a directory on your local development machine that will contain the template's generated bundle.
2. Use the Databricks CLI to run the `pipelines init` command:

   ```bash
   databricks pipelines init
   ```
3. For `Unique name for this project`, leave the default value of `my_pipeline_project`, or type a different value, and then press `Enter`. This determines the name of the root directory for this bundle. This root directory is created within your current working directory.
4. For `Initial catalog`, enter the name of an existing Unity Catalog catalog.
5. For `Use a personal schema for each user working on this project?`, select `yes`.
6. For `Initial language for this project`, select `python`.
