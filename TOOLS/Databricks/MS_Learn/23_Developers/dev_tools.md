---
id: "TOOLS/Databricks/MS_Learn/23_Developers/dev_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Developer tools use cases

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the tools you can use to develop applications that integrate with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides an ecosystem of tools to help you develop applications and solutions that integrate with Azure Databricks and programmatically manage Databricks resources and data.

This page has tool recommendations for common developer scenarios. For a complete overview of developer tools, see [Develop on Databricks](<developers/_index.md>). For best practices, see [Developer best practices on Databricks](<best_practices/_index.md>).

| Tool | When to use |
| --- | --- |
| [SSH tunnel](<../15_Machine_learning/ssh_tunnel/_index.md>) [Visual Studio Code and Cursor extension](<vscode_ext.md>) [PyCharm Databricks plugin](https://www.jetbrains.com/help/pycharm/databricks.html) For other IDEs, use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) with [Databricks Connect](<databricks_connect_fba110.md>) | - Interactive development and debugging from a local IDE |
| [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) | - Direct interaction with Databricks from the command line - Shell scripting - Experimentation - Invoke the REST API directly - Manage local authentication profiles - Sync code from the IDE to the Databricks workspace |
| [Declarative Automation Bundles](<bundles_ac2b9f.md>) (a feature of the CLI) | - Manage workflows and deploy projects to Databricks - Automate user-specific flows - Apply CI/CD best practices - Co-version, co-author, and co-deploy your resources and assets as one unit - Supports the most common resources |
| [Databricks Terraform provider](<terraform/_index.md>) | - Provision resources outside of Databricks, such as cloud accounts, metastores, and account-level identities - Administer and create Databricks workspaces and metastores - Use with existing Terraform-based infrastructure as code and CI/CD workflows - Enforce permissions - Guarantee environment portability and disaster recovery - Many supported resources |
| [Databricks Python SDK](<sdk_python/_index.md>) [Databricks JavaScript SDK](<sdk_javascript.md>) [Databricks Java SDK](<sdk_java/_index.md>) [Databricks Go SDK](<sdk_go/_index.md>) [Databricks R SDK](<sdk_r/_index.md>) | - Application development - Integrate with existing deployment systems - Create custom Databricks workflows and web services |
| [SQL drivers](<sql_drivers_tools.md>) | - Run SQL commands and scripts from client applications |
| [Databricks REST API](<rest_api/_index.md>) | - Automate processes where an SDK in your preferred programming language is not available - Access to almost all Databricks resources - Advanced scenarios only |
