---
id: "TOOLS/Databricks/MS_Learn/19_Apps/configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/configuration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a Databricks app

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/configuration)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure app templates, permissions, authorization, and request handling for your Databricks apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/configuration](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/configuration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you define how your app runs or what dependencies it needs, you typically start by creating and configuring the app in your Azure Databricks workspace. This includes choosing a template or building from scratch and setting up authorization and permissions. These steps establish the app's identity and access model in the workspace.

Use the following topics to learn how to create and configure your app:

| **Topic** | **Description** |
| --- | --- |
| [Create an app from a template](<create_app_template.md>) | Start a new app using a built-in template that includes example files. |
| [Create a custom app](<create_custom_app.md>) | Build a new app from scratch, with full control over file structure and logic. |
| [Configure authorization](<auth/_index.md>) | Define how your app authorizes requests from users and handles identity. |
| [Configure permissions](<permissions.md>) | Control which users can install or interact with your app in a workspace. |
| [Apply tags](<tags.md>) | Organize and categorize your app using tags for easier management and discovery. |
| [Configure networking](<networking/_index.md>) | Set up ingress and egress controls to manage how your app connects to the internet and internal resources. |
| [Configure app execution](<app_runtime.md>) | Configure an `app.yaml` file to define how your app runs. |
| [Access HTTP headers](<http_headers.md>) | Read request headers in your app logic. |
