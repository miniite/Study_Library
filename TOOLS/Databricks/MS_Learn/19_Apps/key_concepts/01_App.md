---
id: "TOOLS/Databricks/MS_Learn/19_Apps/key_concepts/01_App"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Key concepts in Databricks Apps - App

[← overview](<_index.md>) · [Template →](<02_Template.md>) · section 1/6 of [Key concepts in Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about key concepts in Databricks app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Databricks app is a web application that runs as a containerized service on the Azure Databricks serverless platform. Developers use supported frameworks such as Streamlit, Dash, or Gradio to build apps that deliver interactive data or AI experiences within a Azure Databricks workspace.

Each app includes its own configuration, identity, and isolated runtime environment. Because apps belong to a specific workspace, they can access workspace-level resources like SQL warehouses and account-level resources like Unity Catalog. Developers can also choose to share apps with users outside the workspace but within the same Azure Databricks account.

Although the app container runs on the Azure Databricks serverless infrastructure, the app itself can connect to both serverless and non-serverless resources. Conceptually, an app acts as a control plane service that hosts a web UI and accesses available Azure Databricks data plane services. For more information, see the [Databricks architecture overview](<../../17_Architecture/high_level_architecture.md>).

To launch and manage apps, go to the **Apps** section in the workspace UI.

## Architecture and isolation

Databricks apps are built on top of the same architecture as serverless compute and benefit from the same isolation layers, including dedicated compute resources, network segmentation, encryption at rest and in transit, and the principle of least privilege. For networking configuration details, see [Configure networking for Databricks Apps](<../networking/_index.md>).

## App URL

Databricks automatically assigns each app a unique URL when you create it. The URL follows this format:

```
https://<app-name>-<workspace-id>.<region>.databricksapps.com
```

Where:

- `<app-name>` is the name you provide when creating the app
- `<workspace-id>` is the unique identifier for your workspace
- `<region>` is the cloud region where your workspace is located

You can't change the URL after you create the app. If you need a different URL, create a new app with a different name.
