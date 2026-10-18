---
id: "TOOLS/Databricks/MS_Learn/19_Apps/app_development"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-development"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Databricks apps

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-development)

<!-- explainer:start -->
> **From Microsoft Learn** - This article has details for creating data and AI apps with Databricks Apps, including how to use Databricks features with your apps and important information for developing apps using the supported frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-development](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-development); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To build data and AI apps with Databricks Apps, you can use any IDE that supports Python, such as PyCharm, IntelliJ IDEA, or Visual Studio Code. Azure Databricks recommends using the Databricks IDE extension, but you can also edit your code in the [Databricks notebook and file editor](<../20_Notebooks/notebook_editor/_index.md>).

The Databricks Apps environment automatically sets several environment variables, such as the URL of the Azure Databricks workspace running the app and values required for authentication. Many apps also need custom configuration, such as a specific command to run the app or parameters for accessing a SQL warehouse. Use the `app.yaml` file to define these settings.

Note

App files can't exceed 10 MB. If any file in the app directory exceeds this limit, deployment fails with an error.

To develop an app locally:

- Build and test your app in your preferred IDE.
- Run the app locally at the command line and preview it in your browser.
- When the app is complete and tested, move the code and required files to your Azure Databricks workspace.

Use the following topics to support your app development:

| **Topic** | **Description** |
| --- | --- |
| [App environment](<system_env.md>) | Learn about available binaries, environment variables, and resource defaults. |
| [Define the app runtime](<app_runtime.md>) | Specify how your app runs, including the command, arguments, and default settings. |
| [Configure compute size](<compute_size.md>) | Select the CPU and memory for your app to match workload requirements. |
| [Add resources](<resources.md>) | Include static files or other assets that your app depends on at runtime. |
| [Define environment variables](<environment_variables.md>) | Configure environment variables for authentication, workspace access, or app-specific settings. |
| [Manage dependencies](<dependencies/_index.md>) | Define Python dependencies using `pip` or `uv`, and Node.js dependencies using `npm`. |
| [Connect using token authentication](<connect_local/_index.md>) | Connect to an API app from a local development environment using token authentication. |
| [Databricks AppKit](https://developers.databricks.com/docs/appkit/v0/) | Accelerate app development with a Node.js and React SDK that provides type-safe database queries, pre-built UI components, and a plugin system. |
