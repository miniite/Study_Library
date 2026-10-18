---
id: "TOOLS/Databricks/MS_Learn/23_Developers/developers/02_Build_custom_apps_and_solutions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/developers/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop on Databricks - Build custom apps and solutions

[← Start coding in the workspace](<01_Start_coding_in_the_workspace.md>) · [Connect to Databricks →](<03_Connect_to_Databricks.md>) · section 2/5 of [Develop on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about Databricks APIs and tools for developing collaborative data science, data engineering, and data analysis solutions in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/developers/](https://learn.microsoft.com/en-us/azure/databricks/developers/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides tools for both workspace and local development. In the workspace you can create apps using the UI, data is easily accessible in Unity Catalog volumes and workspace files, workspace-only features such as the Genie Code for debugging are available, other functionality such as notebooks are fully-featured, and source control is available with Git folders.

Alternatively, develop custom solutions using an IDE on your local machine to take advantage of the full functionality of a rich development environment. Local development supports a [wider range of languages](<../languages.md>), which means language-dependent features such as debugging and test frameworks are available to support larger projects, along with direct access to source control.

For tool usage recommendations, see [Developer tools use cases](<../dev_tools.md>).

| Feature | Description |
| --- | --- |
| [Authenticate and authorize](<../auth.md>) | Configure authentication and authorization for your tools, scripts, and apps to work with Azure Databricks. |
| [Databricks Apps](<../../19_Apps/databricks_apps.md>) | Create secure data and AI custom applications on the Databricks platform, which you can share with other users. |
| [Databricks extension for Visual Studio Code](<../vscode_ext.md>) | Connect to your remote Azure Databricks workspaces from [Visual Studio Code](https://code.visualstudio.com) for easy configuration of your connection to the Databricks workspace, and a UI for managing Databricks resources. |
| [PyCharm Databricks plugin](https://www.jetbrains.com/help/pycharm/databricks.html) | Configure a connection to a remote Databricks workspace and run files on Databricks clusters from PyCharm. This plugin is developed and provided by JetBrains in partnership with Databricks. |
| [Databricks SDKs](<../sdks.md>) | Automate your interactions with Databricks using an SDK, instead of calling the [REST APIs](<../rest_api/_index.md>) directly. The SDKs are also available in the workspace.   - [Databricks SDK for Python](<../sdk_python/_index.md>) - [Databricks SDKs for JavaScript](<../sdk_javascript.md>) - [Databricks SDK for Go](<../sdk_go/_index.md>) - [Databricks SDK for Java](<../sdk_java/_index.md>) - [Databricks SDK for R](<../sdk_r/_index.md>) |
