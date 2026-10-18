---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial_apps/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Develop a Databricks app locally with Databricks Connect - Requirements

[← overview](<_index.md>) · [Step 5: Modify the app and test locally →](<02_Step_5_Modify_the_app_and_test_loc.md>) · section 1/3 of [Tutorial: Develop a Databricks app locally with Databricks Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Complete a tutorial that demonstrates how to develop a Databricks app that uses Databricks Connect for Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Your Databricks workspace and local development environment must meet the requirements for Databricks Apps. See [Set up your Databricks Apps workspace and development environment](<../../19_Apps/configure_env.md>).
- Your Databricks workspace must have Unity Catalog enabled and [serverless compute](<../../18_Compute/serverless.md>) available (enabled by default in workspaces with Unity Catalog).
- Databricks CLI version 0.250.0 or above is installed on your local machine. To check your installed version of the Databricks CLI, run the command `databricks -v`. To install the Databricks CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- Python 3.11 is installed on your local machine.

## Step 1: Configure authentication and serverless compute

This tutorial uses serverless compute and Databricks [OAuth user-to-machine (U2M) authentication](<../oauth_u2m/_index.md>) and a Databricks [configuration profile](<../config_profiles.md>) for authenticating to your Databricks workspace.

Use the Databricks CLI to initiate OAuth login by running the following command. Use `DEFAULT` as the profile name and complete the on-screen instructions to log in to your Databricks workspace.

```bash
databricks auth login --configure-serverless --host <workspace-url>
```

## Step 2: Create an app

Now create a Databricks app in the workspace.

1. In your Databricks workspace, click **+ New** > **App** in the left sidebar.
2. Under **Install from a template**, go to the **Dash** tab.
3. Choose the **Hello world** template.
4. Name the app **dash-hello-world** and click **Install**.

This creates a new app based on the selected template, deploys it to your workspace, and starts it. To view the app, click the **Running** URL at the top of the **Overview** page:

![View the hello world app](<../../_media/dash_hello_world_0edff6_bd918e.png>)

## Step 3: Copy the app to your local machine

Next, download the app source code to your local machine.

1. Copy the first command under **Sync the files** on the app page.
2. In a local terminal, create a directory `dash-hello-world`, then run the copied command, for example:

   ```bash
   mkdir dash-hello-world
   cd dash-hello-world
   databricks workspace export-dir /Workspace/Users/someone@example.com/databricks_apps/dash-hello-world_2025_12_01-18_38/dash-hello-world-app .
   ```

The command copies two new files to the directory named `app.py` and `app.yaml`. `app.yaml` defines the app’s configuration, including its entry point and permissions. `app.py` contains the code that implements the app’s functionality and user interface.

## Step 4: Add Databricks Connect

Create a Python virtual environment for your Databricks app and add `databricks-connect` as a requirement.

1. Create a virtual environment called `.myvenv` at the root of the project folder and activate it:

   ```bash
   python3.11 -m venv .myvenv
   source .myvenv/bin/activate
   ```
2. Update your app dependencies in the `requirements.txt` in your project. Add `databricks-connect==15.4.*`:

   ```
   dash== 3.3.*
   dash-bootstrap-components==2.0.*
   pandas
   plotly==6.5.*
   databricks-sql-connector
   databricks-sdk
   python-dotenv
   dash-ag-grid
   databricks-connect==15.4.*
   ```
3. Install the dependencies in `requirements.txt` into your virtual environment:

   ```bash
   pip install -r requirements.txt
   ```
