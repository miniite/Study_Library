---
id: "TOOLS/Databricks/MS_Learn/19_Apps/databricks_apps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Apps

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/)

<!-- explainer:start -->
> **From Microsoft Learn** - Get a conceptual overview of Databricks Apps and learn about its main use cases, requirements, and limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps enables developers to build and deploy secure data and AI applications directly on the Databricks platform, which eliminates the need for separate infrastructure. Apps run on the serverless platform and integrate with key platform services, including Unity Catalog for data governance, Databricks SQL for querying data, and OAuth for authentication. Common use cases include interactive dashboards, RAG chat apps, data entry forms, and custom operational interfaces.

Develop apps locally using Python or Node.js, then deploy them to a workspace and move them between workspaces. Popular Python frameworks include Streamlit, Dash, and Gradio. Node.js frameworks such as React, Angular, Svelte, and Express are also supported.

Apps are billed per hour of compute time while running, based on provisioned capacity. You can create a limited number of apps per workspace. For details, see [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits) and [Configure compute resources for a Databricks app](<compute_size.md>). For Free Edition limits, see [Databricks Free Edition limitations](<../03_Sign_up_for_Databricks/free_edition_limitations.md>).

Databricks apps require a Premium tier workspace.

## Get started

| Feature | Description |
| --- | --- |
| [Get started with apps](<get_started.md>) | Create and deploy your first app. |
| [Key concepts in apps](<key_concepts/_index.md>) | Learn about core concepts, including app structure, resources, state, and authorization. |

## Development and deployment

| Feature | Description |
| --- | --- |
| [Set up your environment](<configure_env.md>) | Configure your local development environment for building apps. |
| [Configure apps](<configuration.md>) | Configure app settings, permissions, networking, and authorization. |
| [Apps environment](<system_env.md>) | Learn about available binaries, environment variables, and resource defaults. |
| [Develop apps](<app_development.md>) | Build apps using Python or Node.js with supported frameworks. |
| [Deploy apps](<deploy/_index.md>) | Deploy apps to make them accessible in the workspace. |
| [CI/CD for apps](<cicd_github_actions/_index.md>) | Automate app deployments from GitHub using GitHub Actions and Declarative Automation Bundles. |

## Management and operations

| Feature | Description |
| --- | --- |
| [Monitor apps](<monitor/_index.md>) | Monitor logs, audit events, costs, and app insights. |
| [App telemetry](<observability/_index.md>) | Configure app telemetry to collect traces, logs, and metrics in Unity Catalog. |
| [Embed apps](<embed.md>) | Embed apps in external websites and applications. |
| [Best practices for apps](<best_practices.md>) | Follow recommended practices for app development and deployment. |

## Compliance standard support

Databricks Apps is turned on by default for workspaces with the compliance security profile enabled, in all regions where the selected compliance standard is available. For region-level support, see [Compliance security profile](<../26_Security_compliance/security_profile.md>).
