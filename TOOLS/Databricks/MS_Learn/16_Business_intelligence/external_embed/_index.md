---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/external_embed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is embedding for external users?

**Learn page, split into 10 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to implement embedding for external users to control access and manage permissions for embedded dashboards from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how embedding for external users works, how to configure your Azure Databricks workspace for secure sharing of embedded dashboards, and how to use sample applications to get started. Embedding for external users uses a service principal and scoped access tokens to authenticate and authorize access to embedded dashboards. This approach lets you share dashboards with viewers outside of your organization, such as partners and customers, without provisioning Azure Databricks accounts for those users.

To learn about other embedding options, including embedding dashboards for users within your organization, see [Embed a dashboard](<../embedding.md>).

## Sections (read in order)

1. [How embedding for external users works](<01_How_embedding_for_external_users_w.md>)
2. [Ask Genie is not available in external embedding](<02_Ask_Genie_is_not_available_in_exte.md>)
3. [Setup overview](<03_Setup_overview.md>)
4. [Prerequisites](<04_Prerequisites.md>)
5. [Step 1: Create a service principal](<05_Step_1_Create_a_service_principal.md>)
6. [Step 3: Assign permissions to your service principal](<06_Step_3_Assign_permissions_to_your.md>)
7. [Step 4: Use the example app to authenticate and generate tokens](<07_Step_4_Use_the_example_app_to_auth.md>)
8. [Step 5: Run the example application](<08_Step_5_Run_the_example_application.md>)
9. [Configuration options](<09_Configuration_options.md>)
10. [Control dashboard filters programmatically](<10_Control_dashboard_filters_programm.md>)
