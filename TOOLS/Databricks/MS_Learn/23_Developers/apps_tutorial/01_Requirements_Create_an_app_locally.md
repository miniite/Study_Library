---
id: "TOOLS/Databricks/MS_Learn/23_Developers/apps_tutorial/01_Requirements_Create_an_app_locally"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks apps using Declarative Automation Bundles - Requirements + Create an app locally

[← overview](<_index.md>) · [Develop and debug the app locally →](<02_Develop_and_debug_the_app_locally.md>) · section 1/5 of [Manage Databricks apps using Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Complete a tutorial that demonstrates how to develop and deploy Databricks apps using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Your Databricks workspace and local development environment must meet the requirements for Databricks Apps. See [Set up your Databricks Apps workspace and development environment](<../../19_Apps/configure_env.md>).
- Databricks CLI version 0.250.0 or above. To check your installed version of the Databricks CLI, run the command `databricks -v`. To install the Databricks CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).

First, create a Databricks app. Apps are developed in Python using popular frameworks, such as Dash or Gradio. You can build a Databricks app locally from scratch, create one in the Databricks workspace and then sync the files to your local machine, or get a Databricks sample app from GitHub.

- To build an app from scratch:

  1. Follow a quick start tutorial for a framework:

     - [Dash](https://dash.plotly.com/tutorial)
     - [Flask](https://flask.palletsprojects.com/en/stable/quickstart/)
     - [Gradio](https://www.gradio.app/guides/quickstart)
     - [Shiny](https://shiny.posit.co/py/get-started/)
     - [Streamlit](https://docs.streamlit.io/get-started/tutorials/create-an-app)
  2. Add an `app.yaml` file to the root of your project to define how to run your main Python app. For example:

     For a Streamlit app:

     ```yaml
     command: ['streamlit', 'run', 'app.py']
     ```

     Or for a Dash app:

     ```yaml
     command: ['python', 'app.py']
     ```
- To create an app in the workspace and sync it locally:

  1. Follow the steps in [Get started with Databricks Apps](<../../19_Apps/get_started.md>) to create an app in the UI.
  2. Create a local directory for the app and `cd` into it:

     ```bash
     mkdir hello-world-app
     cd hello-world-app
     ```
  3. Sync the app files locally. You can copy the `databricks workspace export-dir` command from the app installation page in the workspace UI and run it at your command line. For example:

     ```bash
     databricks workspace export-dir /Workspace/Users/someone@example.com/databricks_apps/hello-world_2025_05_09-17_43/hello-world-app .
     ```

     This downloads the app files in the workspace directory to the `hello-world-app` directory on your local machine.
- To get a Databricks sample app from GitHub:

  1. Clone the Databricks [app templates GitHub repository](https://github.com/databricks/app-templates):

     ```bash
     git clone https://github.com/databricks/app-templates
     ```
  2. Choose one of the sample apps as a simple app project.

### Add an existing app to an existing bundle

If you have a Databricks app in your workspace, and have an existing bundle that you want to add the app to, you can use the `databricks bundle generate app` command. This command generates a configuration file for the app and downloads all source code files for the app, and adds these to your bundle. For example:

```bash
databricks bundle generate app --existing-app-name hello-world-app
```

After you have generated the app configuration in your bundle, use the `databricks bundle bind` command to keep the app in the workspace and bundle in sync.

For more information about `databricks bundle generate` and `databricks bundle bind`, see [`bundle` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands).
