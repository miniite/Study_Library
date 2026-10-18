---
id: "TOOLS/Databricks/MS_Learn/23_Developers/apps_tutorial/02_Develop_and_debug_the_app_locally"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks apps using Declarative Automation Bundles - Develop and debug the app locally

[← Requirements + Create an app locally](<01_Requirements_Create_an_app_locally.md>) · [Deploy the app to the workspace →](<03_Deploy_the_app_to_the_workspace.md>) · section 2/5 of [Manage Databricks apps using Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Complete a tutorial that demonstrates how to develop and deploy Databricks apps using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/apps-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Next, continue developing your app locally. Launch and debug the app using the `databricks apps run-local` command. This command starts an app proxy which is used to proxy requests to the app itself and injects necessary Databricks app-related headers.

1. To install all dependencies, prepare the virtual environment, and start the app and debugger, use the `run-local` command with the `--prepare-environment` and `--debug` options:

   ```bash
   databricks apps run-local --prepare-environment --debug
   ```

   This command uses `uv` to prepare the virtual environment and the debugger is based on `debugpy`.
2. Navigate to `http://localhost:8001` to view your app.
3. Set breakpoints to debug your app. In Visual Studio Code, install the Python debugger, then select **Run** > **Start Debugging** and then **Remote Attach**.

   The proxy starts on port 5678, but you can configure it using the `--port` option.
